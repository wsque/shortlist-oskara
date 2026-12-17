# Шортлист Оскара

Тёмный адаптивный каталог 20 фильмов: постеры, оценки по трём критериям, мини-рецензии и топ‑5 по среднему баллу. В форме оценивания есть переключатель «Егор / Алина», а отдельная ссылка ведёт на Кинопоиск.

## Публикация на GitHub Pages

Загрузите `index.html` в корень репозитория. В GitHub откройте **Settings → Pages**, выберите **Deploy from a branch**, ветку `main`, папку `/ (root)`, нажмите **Save**. В этом разделе появится адрес сайта.

## Общие оценки для Егора и Алины

Сейчас оценки сохраняются в браузере устройства. Чтобы они были общими:

1. Создайте проект в Supabase и откройте **SQL Editor → New query**.
2. Выполните SQL ниже.
3. В **Project Settings → API** скопируйте **Project URL** и **publishable key** (или legacy `anon` key). Вставьте их в `SUPABASE_URL` и `SUPABASE_KEY` в начале скрипта в `index.html`.
4. Загрузите обновлённый файл в GitHub. Оценки будут синхронизироваться между посетителями.

```sql
create table if not exists public.reviews (
  film_id text not null,
  reviewer text not null,
  movie_score integer not null check (movie_score between 1 and 10),
  acting_score integer not null check (acting_score between 1 and 10),
  story_score integer not null check (story_score between 1 and 10),
  review text not null default '' check (char_length(review) <= 500),
  updated_at timestamptz not null default now(),
  primary key (film_id, reviewer)
);

alter table public.reviews drop constraint if exists reviews_reviewer_check;
update public.reviews set reviewer = case reviewer
  when 'Я' then 'Егор'
  when 'Подруга' then 'Алина'
  else reviewer
end;
alter table public.reviews add constraint reviews_reviewer_check
  check (reviewer in ('Егор', 'Алина'));

alter table public.reviews enable row level security;
grant select, insert, update on public.reviews to anon;

create policy "Anyone can read reviews" on public.reviews
  for select to anon using (true);
create policy "Anyone can add reviews" on public.reviews
  for insert to anon with check (true);
create policy "Anyone can update reviews" on public.reviews
  for update to anon using (true) with check (true);
```

Не вставляйте `service_role` или secret key в `index.html`. При такой настройке любой, у кого есть ссылка, сможет менять записи под обоими именами. Для защиты от посторонних понадобится вход через аккаунты Supabase Auth.

Постеры загружаются с Кинопоиска по ID и вписываются целиком в широкие карточки. Нажатие на карточку открывает форму; ссылка на Кинопоиск находится внутри неё.
