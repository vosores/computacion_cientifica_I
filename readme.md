# 📘 Taller de Modelamiento Matemático  
## Python científico y métodos numéricos

---

<p align="center">
  <b>NumPy · Simulación · Ecuaciones Diferenciales · Métodos Numéricos</b>
</p>

---

## 🎯 Objetivo del curso

Desarrollar herramientas de **computación científica en Python** para:

- modelar fenómenos matemáticos,
- aproximar soluciones de ecuaciones diferenciales,
- analizar precisión y estabilidad de métodos numéricos.

---

## Contenidos (Día 1)

### 🔹 Fundamentos de Python científico

- Listas y estructuras básicas
- Introducción a `NumPy`
- Creación de vectores y matrices

```python
import numpy as np

A = np.zeros((2,3))
A = np.ones((2,3))
A = np.full((2,4), 3)
```

---

### 🔹 Indexación y manipulación de datos

- Índices desde cero
- Índices negativos
- Acceso a matrices

```python
A[0,0]   # primer elemento
A[-1,-1] # último elemento
```

---

### 🔹 Operadores en Python

| Tipo | Operadores |
|------|-----------|
| Asignación | `=`, `+=`, `-=`, `*=`, `/=` |
| Comparación | `==`, `is`, `is not` |
| Pertenencia | `in`, `not in` |

```python
a = [1,2,3]
b = [1,2,3]

a == b  # True
a is b  # False
```

---

### 🔹 Control de flujo

```python
while True:
    x = input("Salir: ")
    if x == "salir":
        break
```

---

## Aproximación numérica

### 🔹 Serie de Taylor

y(x+h) = y(x) + h y'(x) + (h²/2)y''(x) + ...

---

### 🔹 Aproximación de derivadas

| Método | Fórmula | Orden |
|--------|--------|-------|
| Adelante | (y(x+h)-y(x))/h | O(h) |
| Centrada | (y(x+h)-y(x-h))/(2h) | O(h²) |

---

### 🔹 Conceptos clave

- Consistencia → error → 0 cuando h → 0  
- Orden → rapidez del error  
- Aproximar lo continuo con datos discretos  

---

## Métodos numéricos para EDOs

### 🔹 Método de Euler

y_{n+1} = y_n + h f(x_n, y_n)

---

### 🔹 Runge–Kutta 4

```python
def rk4(f, t, y, h):
    k1 = f(t, y)
    k2 = f(t + h/2, y + h*k1/2)
    k3 = f(t + h/2, y + h*k2/2)
    k4 = f(t + h, y + h*k3)

    return y + (h/6)*(k1 + 2*k2 + 2*k3 + k4)
```

---

### 🔹 Sistemas de EDOs

y' = f(t, y)

Ejemplo:

y1' = y2  
y2' = -y1  

---

## 🎥 Fenómeno físico

Efecto Dzhanibekov  
https://www.youtube.com/watch?v=1VPfZ_XzisU

---

## Código del curso

Pronto ...
---

## Recursos

- Git: https://vosores.github.io/cheat_sheet_git.html  
- Linux: https://vosores.github.io/cheat_sheet_linux.html  
- Python: https://vosores.github.io/cheat_sheet_python.html  
- Python científico: https://vosores.github.io/cheat_sheet_python_cientifico.html  

---

## Profesor

Dr. Víctor Osores  
Universidad Católica del Maule


