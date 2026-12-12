# Лабораторна робота №3. Модифікація даних та керування транзакціями

## Загальна інформація

**Здобувач освіти:** Циплюк Дмитро

**Група:** ІПЗ-31

**СУБД:** PostgreSQL (Supabase)

**Обраний рівень складності:** 2

## Мета роботи

Ознайомитися з командами модифікації даних SQL, навчитися додавати, змінювати та видаляти записи, використовувати транзакції, точки збереження та механізми блокування рядків.

## Виконання завдань

### Рівень 1

#### 1. Створення таблиць

Для виконання лабораторної роботи створено таблиці для інформаційної системи бібліотеки:

- `authors` — автори книг;
- `books` — книги;
- `readers` — читачі;
- `lendings` — видача книг;
- `reservations` — бронювання;
- `audit_log` — журнал змін.

Використано первинні та зовнішні ключі, обмеження `NOT NULL`, `UNIQUE`, `CHECK`.

<img width="610" height="198" alt="image" src="https://github.com/user-attachments/assets/5d7166ca-d469-42f0-8e5c-77139546ca55" />



#### 2. Додавання даних (INSERT)

Додано тестові записи про авторів, книги та читачів.

```sql
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
('Тарас', 'Шевченко', 1814, 'Україна'),
('Іван', 'Франко', 1856, 'Україна'),
('Леся', 'Українка', 1871, 'Україна');

INSERT INTO readers (
    first_name, last_name, email, phone, library_card_number
)
VALUES (
    'Олена', 'Петренко', 'olena.petrenko@email.com',
    '+380501234567', 'LIB-2024-001'
);
```


<img width="1550" height="462" alt="image" src="https://github.com/user-attachments/assets/02a81776-d353-4e17-9cc1-ab397ae10262" />


#### 3. Перегляд даних (SELECT)

Для перевірки інформації використано запити:

```sql
SELECT * FROM authors;
SELECT * FROM books;
SELECT * FROM readers;
```

<img width="1033" height="418" alt="image" src="https://github.com/user-attachments/assets/493b11cf-7e99-4557-b33e-ad78d38ea725" />

<img width="1552" height="620" alt="image" src="https://github.com/user-attachments/assets/9e36d2f1-0f97-40dc-b868-e9d6aa25f880" />



Отримано записи з таблиць авторів, книг та читачів.

#### 4. Оновлення даних (UPDATE)

Виконано зміну кількості доступних примірників книги:

```sql
UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;
```

<img width="600" height="632" alt="image" src="https://github.com/user-attachments/assets/dd25bc4d-ad18-4bdf-89e0-c61f55bf3fb7" />




#### 5. Транзакція видачі книги

Для оформлення видачі книги використано транзакцію:

```sql
BEGIN;

INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (2, 1, CURRENT_DATE + 14);

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 2 AND available_copies > 0;

COMMIT;
```

<img width="1580" height="782" alt="image" src="https://github.com/user-attachments/assets/a287180e-2de6-48a8-9601-7602e1bebbf7" />





#### 6. Скасування змін (ROLLBACK)

Перевірено роботу скасування транзакції:

```sql
BEGIN;

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 3;

ROLLBACK;
```
<img width="828" height="586" alt="image" src="https://github.com/user-attachments/assets/d7f8591e-a669-42f9-b26f-f76ebb200abd" />

Зміни скасовано, початкові дані залишилися без змін.

#### 7. Видалення даних (DELETE)

Додано тестового читача та виконано видалення неактивних читачів, які не мають незавершених видач книг.

```sql
DELETE FROM readers
WHERE status = 'Inactive'
AND reader_id NOT IN (
    SELECT reader_id
    FROM lendings
    WHERE return_date IS NULL
);
```

<img width="1428" height="737" alt="image" src="https://github.com/user-attachments/assets/49b43e2e-6f53-4e45-b7c7-cc4a96853140" />



Тестового неактивного читача видалено з таблиці.

### Рівень 2

#### 8. Створення таблиць бронювання та журналу змін

Створено додаткові таблиці `reservations` та `audit_log`.

Таблиця `reservations` зберігає інформацію про бронювання книг.

Таблиця `audit_log` використовується для збереження історії змін у базі даних.




#### 9. Повернення книги

Використано транзакцію для повернення книги та оновлення кількості доступних примірників:

```sql
BEGIN;

WITH returned AS (
    UPDATE lendings
    SET return_date = CURRENT_DATE
    WHERE lending_id = 1
    AND return_date IS NULL
    RETURNING book_id
)
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id IN (SELECT book_id FROM returned);

COMMIT;
```

<img width="1503" height="672" alt="image" src="https://github.com/user-attachments/assets/8ceee28c-0e0c-4b1a-9bb3-02b2147c86a5" />


Інформацію про повернення книги оновлено, кількість доступних примірників збільшено.

#### 10. Каскадне видалення

Перевірено каскадне видалення пов'язаних записів бронювання:

```sql
DELETE FROM books
WHERE isbn = '978-966-00-0000-0';
```



Після видалення тестової книги пов'язаний запис у таблиці `reservations` також видалено завдяки `ON DELETE CASCADE`.

#### 11. Тригер історії змін

Створено функцію `log_books_changes()` та тригер `books_audit_trigger`.

Тригер відстежує операції `INSERT`, `UPDATE` та `DELETE` над таблицею `books` і записує інформацію про зміни до `audit_log`.

Для перевірки виконано:

```sql
UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = 1
AND available_copies < total_copies;

SELECT * FROM audit_log;
```

<img width="1523" height="416" alt="image" src="https://github.com/user-attachments/assets/5dee3e2c-1013-4a8a-9396-47b051b85fb3" />


Тригер спрацював, інформацію про зміну книги записано до журналу аудиту.

#### 12. Точки збереження (SAVEPOINT)

У другому SQL-файлі перевірено роботу точок збереження та скасування окремих змін.

```sql
BEGIN;

INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Ольга', 'Кобилянська', 1863, 'Україна');

SAVEPOINT after_author;

INSERT INTO books (
    isbn, title, author_id, publication_year,
    genre, total_copies, available_copies
)
VALUES (
    '978-966-03-4566-7',
    'Земля',
    (SELECT author_id FROM authors
     WHERE last_name = 'Кобилянська'),
    1902, 'Роман', 3, 3
);

SAVEPOINT after_book;

UPDATE books
SET genre = 'Тимчасовий жанр'
WHERE isbn = '978-966-03-4566-7';

ROLLBACK TO SAVEPOINT after_book;

COMMIT;
```



Книгу «Земля» успішно додано. Тимчасову зміну жанру скасовано за допомогою `ROLLBACK TO SAVEPOINT`.

#### 13. Блокування рядків (SELECT FOR UPDATE)

У третьому SQL-файлі перевірено механізм блокування рядків:

```sql
BEGIN;

SELECT *
FROM books
WHERE book_id = 1
FOR UPDATE;

COMMIT;
```

<img width="1531" height="162" alt="image" src="https://github.com/user-attachments/assets/b2dbc98c-e3d5-43c1-9e88-15e011fe35a2" />


Запит успішно виконався та отримав блокування вибраного рядка на час транзакції.

#### 14. Перевірка структури бази даних

Для перевірки створених таблиць використано запит:

```sql
SELECT table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

<img width="815" height="591" alt="image" src="https://github.com/user-attachments/assets/898a18f0-deef-445c-80da-04872b940211" />


Отримано перелік таблиць, їхніх стовпців та типів даних. У базі даних присутні всі шість створених таблиць.

## Висновки

Під час виконання лабораторної роботи №3 було створено базу даних бібліотеки та виконано операції додавання, перегляду, оновлення й видалення даних.

Було опрацьовано транзакції `BEGIN`, `COMMIT`, `ROLLBACK`, точки збереження `SAVEPOINT`, каскадне видалення, тригери для ведення журналу змін та блокування рядків за допомогою `SELECT FOR UPDATE`.

Усі три SQL-файли підготовлено та перевірено в середовищі Supabase.

**Самооцінка:** 4

**Обґрунтування:** виконано завдання рівнів 1 та 2.
