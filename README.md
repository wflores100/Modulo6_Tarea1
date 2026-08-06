# Servidor Backend con Node.js y Express.js

## Descripción

Este proyecto consiste en la configuración de un entorno de desarrollo backend utilizando **Node.js**, **npm** y **Express.js**. El servidor expone una API REST sencilla para administrar un listado de estudiantes mediante peticiones HTTP.

## Objetivos

- Configurar un proyecto backend con Node.js.
- Utilizar npm para la administración de dependencias.
- Crear un servidor web con Express.js.
- Implementar endpoints REST.
- Probar peticiones HTTP utilizando LiteClient o herramientas similares.

---

## Tecnologías utilizadas

- Node.js
- Express.js
- npm
- Dotenv
- JavaScript (ES Modules)

---

## Instalación

### 1. Clonar el repositorio

### bash
git clone https://github.com/usuario/nombre-del-proyecto.git


### 2. Entrar al proyecto

# bash
cd nombre-del-proyecto
#

### 3. Instalar dependencias

#bash
npm install


### 4. Crear el archivo `.env`

# env
PORT=3000

### 5. Ejecutar el servidor

# bash
npm start


o

# bash
node index.js


Si utilizas nodemon:

# bash
npm run dev


---

## Estructura del proyecto

proyecto/
│
├── node_modules/
├── .env
├── package.json
├── package-lock.json
├── index.js
└── README.md


---

## Endpoints disponibles

### Obtener todos los estudiantes

**GET**


http://localhost:3000/estudiantes


Respuesta:

# json
[
  {
    "nombre": "Alejandro",
    "edad": 20
  }
]


---

### Obtener un estudiante por ID

**GET**


http://localhost:3000/estudiantes/:id


Ejemplo:

http://localhost:3000/estudiantes/1


---

### Agregar un estudiante

**POST**

http://localhost:3000/estudiantes

Body (JSON):

# json
{
    "nombre": "Carlos",
    "edad": 22,
    "carrera": "Ingeniería en Sistemas"
}


Respuesta esperada:

# json
{
    "mensaje": "Estudiante agregado correctamente",
    "estudiante": {
        "nombre": "Carlos",
        "edad": 22,
        "carrera": "Ingeniería en Sistemas"
    }
}


---

### Actualizar un estudiante

**PUT**

http://localhost:3000/estudiantes/:id

Ejemplo:

http://localhost:3000/estudiantes/1

Body:

# json
{
    "nombre": "Carlos López",
    "edad": 23,
    "carrera": "Ingeniería en Software"
}

---

### Eliminar un estudiante

**DELETE**

http://localhost:3000/estudiantes/:id

Ejemplo:

http://localhost:3000/estudiantes/1

---

## Pruebas de la API

Los endpoints pueden probarse utilizando:

- LiteClient para Visual Studio Code.
- Thunder Client.
- Postman.
- Insomnia.

Para las peticiones **POST** y **PUT**, el encabezado debe ser:

Content-Type: application/json

---

## Dependencias

Instalar Express:

# bash
npm install express


Instalar Dotenv:

# bash
npm install dotenv

Instalar Nodemon (opcional):

# bash
npm install --save-dev nodemon

---

## Scripts

# json
"scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
}


---

## Resultado esperado

Al iniciar el servidor deberá mostrarse un mensaje similar al siguiente:

El servidor está corriendo en http://localhost:3000

---

## Autor

William Alexander Flores Cardona

---

## Licencia

Este proyecto ha sido desarrollado con fines académicos como práctica de configuración de un servidor backend utilizando Node.js y Express.js.