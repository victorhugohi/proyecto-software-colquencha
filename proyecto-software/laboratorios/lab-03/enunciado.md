# Laboratorio 3 - Producto y calidad

**Entrega:** Día 14, martes 1 de diciembre, hasta las 19:00 (virtual, por el paro) · **Puntaje:** 10 pts
**Unidad 4** - Construcción, pruebas y calidad

## Qué se entrega

El **sistema construido y probado**: la base de datos, el backend funcionando, el frontend
conectado, y la matriz de pruebas ejecutada. Es la parte de ingeniería del documento, y la que
demuestra que el proyecto no es solo un plan sino algo que funciona.

Se apoya en el Lab 2: los requerimientos que definiste allí son lo que este sistema tiene que
cumplir, y lo que la matriz de pruebas verifica.

## Qué contiene

### 1. Base de datos (Día 11)
- Esquema **normalizado**: cada cosa repetida es una tabla
- Claves primarias y **foráneas** en cada relación
- Tipos correctos: `DECIMAL` para dinero, `utf8mb4`, ninguna columna que se pueda calcular
- El script `esquema.sql` que crea todo desde cero

### 2. Backend con PHP y PDO (Día 12)
- Al menos un **endpoint** que devuelve datos en JSON
- **Prepared statements** en toda consulta con parámetros (sin excepción)
- Conexión en archivo aparte, con `conexion.ejemplo.php` versionado (el real, no)
- Tipos arreglados: los números salen como números, no como texto

### 3. Frontend conectado y parte del dueño (Día 13)
- La página del módulo pasado consumiendo **tu** endpoint
- Los **tres estados** manejados: cargando, con datos, y con error
- El caso vacío distinguido del caso de error
- **Login del dueño:** tabla `usuarios` con la contraseña guardada como hash (`password_hash`), sesión
  de PHP, y el endpoint con los datos de tus clientes respondiendo **401** sin sesión
- **Panel del día:** dos o tres números del día de tu negocio (pedidos, ventas, reservas), solo con
  sesión

### 4. Matriz de pruebas ejecutada (Día 14)
- Una fila por cada requerimiento del Lab 2
- **Por cada caso normal, al menos uno de error o borde**
- Al menos una prueba de **seguridad** (inyección)
- La matriz **corrida**, con resultado PASA/FALLA anotado y las fallas documentadas

## Cómo se entrega (virtual)

Comprime tu carpeta del proyecto en un archivo `.zip` y mándalo por WhatsApp, o manda el enlace de tu repositorio de
GitHub. Tiene que incluir `esquema.sql`, tus archivos `.php`, la página (`.html`, `.js`, `.css`) y `pruebas.md` con la
matriz corrida. Tu sistema se carga en XAMPP y se prueba tal como lo mandas, también con MySQL apagado.

## Requisitos de forma

- Todo el código en la carpeta del proyecto (con git, si lo usas)
- El sistema **corre**: se puede cargar la base, levantar el backend y usar la página
- La contraseña real **no** está en git

## Cómo se califica

Rúbrica completa en `rubrica.md`.

## Errores que cuestan puntos todos los años

- Concatenar parámetros en el SQL en vez de usar prepared statements (vulnerable a inyección)
- Guardar dinero como `FLOAT` en vez de `DECIMAL`
- Una columna `disponible` guardada en vez de calculada desde `stock`
- El frontend sin manejar el error de red: pantalla en blanco cuando el servidor cae
- Una matriz de pruebas de puros casos "normal", sin bordes ni errores
- Una matriz con todo PASA sin haberla corrido de verdad
- La contraseña real subida a git
- La contraseña del dueño guardada tal cual en la base, en vez de su hash
- Esconder el enlace al panel y creer que eso protege los datos: sin `exigir_login()` en el
  servidor, cualquiera los ve
