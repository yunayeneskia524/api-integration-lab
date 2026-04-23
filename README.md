# API Integration Lab (React)

## Overview

Lab ini berfokus pada integrasi API eksternal ke dalam aplikasi React. Aplikasi akan mengambil data pengguna dari API dan menampilkannya secara dinamis di antarmuka pengguna.

Konsep utama yang digunakan:

* Fetch API
* Asynchronous JavaScript
* State Management dengan React Hooks
* Rendering data dinamis

---

## Learning Objectives

Setelah menyelesaikan lab ini, saya mampu:

* Mengambil data dari API menggunakan `fetch`
* Mengelola state dengan `useState`
* Menggunakan `useEffect` untuk operasi asynchronous
* Menampilkan data API secara dinamis
* Menangani error saat pengambilan data

---

## Project Setup

```bash
npx create-react-app api-integration-lab
cd api-integration-lab
npm start
```

---

## API yang Digunakan

```text
https://jsonplaceholder.typicode.com/users
```

API ini menyediakan data user berupa nama dan email.

---

## Project Structure

```
src/
├── App.js
├── User.js
├── App.css
├── index.js
```

---

## Features Implemented

### 1. Fetch Data dari API

Menggunakan `fetch()` untuk mengambil data user dari API eksternal.

---

### 2. State Management

Menggunakan `useState` untuk:

* Menyimpan data user
* Menangani loading
* Menangani error

---

### 3. useEffect

Digunakan untuk menjalankan fetch data saat komponen pertama kali dimuat.

---

### 4. Rendering Data

Data user ditampilkan menggunakan `.map()` ke dalam komponen `User`.

---

### 5. Error Handling

Menggunakan `try...catch` untuk menangani error saat fetch API.

---

### 6. Loading State

Menampilkan teks "Loading users..." saat data masih diambil.

---

## Expected Output

### Saat Loading

```
Loading users...
```

### Setelah Berhasil

```
User List

Leanne Graham
Email: ...

Ervin Howell
Email: ...
```

---

## Run Project

```bash
npm install
npm start
```

Buka di browser:

```
http://localhost:3000
```

---

## Validation Checklist

### Fetch API

✔ Data berhasil diambil dari API
✔ Tidak terjadi error

### State Management

✔ useState digunakan dengan benar
✔ Data tersimpan dalam state

### useEffect

✔ Berjalan hanya sekali saat load

### Rendering

✔ Data tampil menggunakan `.map()`
✔ Setiap item memiliki `key`

### Error Handling

✔ Error ditangani dengan baik

---

## Challenges Encountered

* Awalnya mengalami kesulitan memahami penggunaan `useEffect`
* Terjadi error saat fetch API karena kesalahan penulisan URL
* Bingung dalam menampilkan data menggunakan `.map()`

---

## Solutions

* Menggunakan `useEffect` untuk menjalankan fetch saat komponen dimuat
* Memperbaiki URL API
* Menggunakan `.map()` untuk menampilkan list data

---

## Technologies Used

* React
* JavaScript (ES6)
* Fetch API
* Create React App

---

## Author

Yuna
