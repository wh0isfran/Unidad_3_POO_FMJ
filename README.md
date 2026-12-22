EchoTech Solutions | Sistema de gestión de RR. HH. y proyectos
Aplicación de consola desarrollada en Python para gestionar recursos humanos, departamentos, proyectos y registros de tiempo de una empresa. Integra servicios externos mediante APIs REST y utiliza SQLite para la persistencia de datos.
Proyecto académico de la asignatura Programación Orientada a Objeto Seguro, de la carrera Analista Programador en INACAP (2026).
Funcionalidades
Usuarios y autenticación: inicio de sesión, registro, listado y eliminación de usuarios, validación de credenciales y permisos según el rol.
Administradores de RR. HH.: registro, consulta, modificación y eliminación de administradores.
Departamentos: registro, consulta, listado y eliminación de departamentos.
Empleados y proyectos: operaciones CRUD (crear, consultar, actualizar y eliminar).
Registros de tiempo: gestión de registros asociados a empleados y proyectos, con consulta y almacenamiento de información meteorológica al crear un registro.
Informes: creación, consulta, edición y eliminación de informes.
Cambio de moneda: consulta del tipo de cambio entre divisas mediante una API externa.
Tecnologías utilizadas
Tecnología	Uso
Python 3.10 o superior	Lógica de la aplicación y programación orientada a objetos (POO)
SQLite	Base de datos relacional y almacenamiento local
Requests	Peticiones HTTP y consumo de APIs REST
Python-dotenv	Configuración mediante variables de entorno
Bandit	Herramienta de análisis estático incluida en las dependencias
Git y GitHub	Control de versiones
Arquitectura y organización del proyecto
La aplicación utiliza una estructura basada en el patrón MVC (Modelo–Vista–Controlador), complementada con el patrón DAO (Data Access Object) para separar las operaciones de acceso a datos y una capa de servicios para las integraciones externas.
```text
Unidad_3_POO_FMJ-main/
├── config/           # Configuración y conexión a SQLite
├── controllers/      # Controladores y flujo de las operaciones
├── models/           # Entidades del sistema y clases DAO
├── services/         # Consumo de APIs externas
├── views/            # Menús, formularios y mensajes en consola
├── main.py           # Punto de entrada de la aplicación
├── requirements.txt  # Dependencias
├── .env.example      # Plantilla de variables de entorno
└── .gitignore        # Archivos excluidos del control de versiones
```
Se aplican conceptos de encapsulamiento, validación mediante propiedades, manejo de excepciones, consultas SQL parametrizadas e integridad referencial mediante claves foráneas. El registro de tiempo y sus datos meteorológicos se almacenan en una misma transacción.
Integración con APIs externas
API	Funcionalidad
Open-Meteo	Obtiene temperatura, humedad y velocidad del viento para Santiago, Valparaíso o Concepción. Los datos se guardan en SQLite junto con el registro de tiempo.
Frankfurter	Consulta el tipo de cambio entre dos monedas mediante códigos de divisa ISO 4217.
La aplicación establece un tiempo máximo de espera para las consultas HTTP y maneja errores de conexión y respuestas inválidas. Si la consulta meteorológica falla, el nuevo registro de tiempo no se guarda. Las consultas externas requieren conexión a Internet.
Roles y permisos
Rol	Módulos disponibles
Administrador RRHH	Todos los módulos, incluida la gestión de usuarios y administradores
Operador	Departamentos, empleados, proyectos, registros de tiempo, informes y cambio de moneda
Empleado	Consulta de cambio de moneda
Instalación y ejecución
1. Requisitos
Python 3.10 o superior.
Git (si se obtiene el proyecto mediante clonación).
Conexión a Internet para instalar las dependencias y consultar las APIs.
Descarga o clona este repositorio y abre su carpeta raíz en una terminal.
2. Crear un entorno virtual e instalar las dependencias
En Windows (PowerShell):
```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```
En Linux o macOS:
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cp .env.example .env
```
3. Configurar las variables de entorno
Abre el archivo `.env` y configura un usuario y una contraseña propios para la cuenta administradora inicial. Conserva las URLs de las APIs de la plantilla si deseas utilizar los servicios predeterminados.
Variable	Descripción
`ADMIN_INITIAL_USER`	Usuario administrador inicial
`ADMIN_INITIAL_CLAVE`	Contraseña inicial, destinada a pruebas locales
`MAX_LOGIN_ATTEMPTS`	Número máximo de intentos de inicio de sesión
`API_CLIMA_URL`	URL del servicio Open-Meteo
`API_MONEDA_URL`	URL del servicio Frankfurter
`REQUEST_TIMEOUT`	Tiempo máximo de espera de las peticiones HTTP, en segundos
No publiques el archivo `.env` ni credenciales reales.
4. Iniciar la aplicación
Windows (PowerShell):
```powershell
.\.venv\Scripts\python.exe main.py
```
Linux o macOS:
```bash
.venv/bin/python main.py
```
En una instalación limpia, la aplicación crea automáticamente el archivo `empresa.db` y sus tablas. Si todavía no existen usuarios, registra la cuenta administradora inicial con las credenciales configuradas en `.env`.
Si se utiliza una base de datos existente, cambiar las variables de entorno no modifica las credenciales de los usuarios ya registrados.
5. Probar el sistema
Inicia sesión con la cuenta administradora.
Crea un departamento, un empleado y un proyecto.
Ingresa un registro de tiempo asociado al empleado y proyecto, seleccionando una ciudad.
Consulta el registro para comprobar los datos meteorológicos almacenados.
Prueba el módulo de cambio de moneda y la gestión de informes.
Seguridad y alcance académico
El sistema almacena las contraseñas como hashes SHA-256, valida las credenciales y restringe el acceso a los módulos según el rol. Para fines de aprendizaje, limita además los intentos de inicio de sesión.
Es una aplicación académica de consola, no un sistema destinado a producción. Como mejoras futuras se consideran el uso de un algoritmo especializado para contraseñas (Argon2id o bcrypt, con sal), pruebas automatizadas y una interfaz gráfica o web. No deben utilizarse datos personales reales en el entorno de demostración.
Autora
Francisca Meléndez Jelves  
Estudiante de Analista Programador — INACAP  
Proyecto académico, 2026.