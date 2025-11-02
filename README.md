# Ejercicios con Java Streams

Este repositorio contiene **4 ejercicios en Java** que utilizan **Streams y colecciones** para procesar datos de distintas clases (`Alumno`, `Producto`, `Libro`, `Empleado`).  
Cada ejercicio demuestra el uso de operaciones como **filter**, **map**, **sorted**, **groupingBy**, **average**, y **collect**.

---

## Cómo ejecutar los ejercicios

###  Requisitos previos
- Tener instalado **Java 17 o superior**.
- Asegurarse de tener configuradas las variables de entorno (`JAVA_HOME`, `PATH`).

###  Compilación
Para compilar un ejercicio, abre una terminal en la carpeta del proyecto y ejecuta:

```bash
javac EjercicioX.java
```

> 🔸 Reemplazá `X` por el número del ejercicio (1, 2, 3 o 4).

### Ejecución
Luego, para ejecutar el programa compilado, usá:

```bash
java EjercicioX
```

Ejemplo:
```bash
javac Ejercicio1.java
java Ejercicio1
```

---

##  Descripción de cada ejercicio

###  Ejercicio 1 – Alumnos y notas
Archivo: `Ejercicio1.java`  
Clase principal: `Ejercicio1`

Este programa gestiona una lista de alumnos con sus notas y cursos.  
Utiliza **Streams** para:
- Filtrar los alumnos aprobados (nota ≥ 7).
- Mostrar los nombres en mayúsculas y ordenados.
- Calcular el promedio general.
- Agrupar alumnos por curso.
- Mostrar las 3 mejores notas.

**Salida esperada (ejemplo):**
```
Alumnos aprobados: [ANA, LAURA, MARIA]
Promedio general: 7.42
3 mejores notas: [9.0, 8.5, 8.0]
Curso A: [Ana (8.5), Maria (9.0), Pedro (5.5)]
...
```

---

### Ejercicio 2 – Productos y categorías
Archivo: `Ejercicio2.java`  
Clase principal: `Ejercicio2`

Simula una lista de productos con su categoría, precio y stock.  
Usa **Streams** para:
- Filtrar productos con precio mayor a 100.
- Ordenarlos de mayor a menor precio.
- Calcular el stock total por categoría.
- Mostrar un string con todos los productos y precios.
- Calcular el precio promedio general y por categoría.

**Ejemplo de salida:**
```
Productos con precio mayor a cien:
  Laptop - $1500.0
  Monitor - $800.0
Stock por categoría: {Oficina=27, Electrónicos=63}
Precio promedio general: $616.6
Precio promedio por categoría: {Oficina=375.0, Electrónicos=737.5}
```

---

### Ejercicio 3 – Libros y autores
Archivo: `Ejercicio3.java`  
Clase principal: `Ejercicio3`

Este ejercicio trabaja con una lista de libros y muestra información usando **Streams**:
- Filtra los libros con más de 300 páginas.
- Calcula el promedio de páginas.
- Cuenta cuántos libros escribió cada autor.
- Muestra el libro más caro.

**Ejemplo de salida:**
```
Libros largos: [1984, Cien años de soledad, El Quijote, Rayuela]
Promedio de páginas: 554.5
Libros por autor: {George Orwell=1, Miguel de Cervantes=1, ...}
Libro más caro: El Quijote - $35.0
```

---

### Ejercicio 4 – Empleados y departamentos
Archivo: `Ejercicio4.java`  
Clase principal: `Ejercicio4`

Analiza una lista de empleados con nombre, departamento, salario y edad.  
Utiliza **Streams** para:
- Mostrar los empleados con salario mayor a $2000.
- Calcular el salario promedio general.
- Calcular la suma total de salarios por departamento.
- Mostrar los dos empleados más jóvenes.

**Ejemplo de salida:**
```
Empleados con salario > 2000:
  Carlos - $4200.0
  Luis - $3500.0
Salario promedio general: $3000.0
Suma de salarios por departamento: {Ventas=4300.0, TI=11500.0, RH=2200.0}
2 empleados más jóvenes: [Maria, Ana]
```

---

## Estructura del proyecto

```
/
├── Ejercicio1.java
├── Ejercicio2.java
├── Ejercicio3.java
├── Ejercicio4.java
└── README.md
```

---

##  Conceptos aplicados
- Programación funcional en Java.
- Streams y operaciones intermedias/finales.
- Agrupamiento y reducción de datos (`groupingBy`, `averagingDouble`, `summingInt`).
- Ordenamiento, filtrado y mapeo de listas.

---

**Autor:** *Tomas Mastropietro*  

