# Gestion-de-eventos
Sistema web para la administración de eventos culturales y directorio de alumnos.
# Sistema de Gestión Escolar y Eventos (UAM-C)

Este es un proyecto escolar de desarrollo web creado para administrar un directorio de alumnos, registrar eventos culturales y asignar instructores. La idea principal es tener un panel de administración funcional donde el Frontend y el Backend se comuniquen dinámicamente.

##  Tecnologías que usamos

**Frontend:**
* HTML5, CSS3 y JavaScript puro (Vanilla JS).
* Bootstrap 5 (para que se vea bien y sea responsivo).
* Fetch API para consumir los datos del servidor sin recargar la página.

**Backend y Base de Datos:**
* Java 17
* Spring Boot (REST API)
* Spring Data JPA / Hibernate
* MySQL

---

##  Cómo correr este proyecto en tu computadora

Si descargaste este código para revisarlo o trabajar en él, sigue estos pasos para que no te marque error de conexión:

### 1. Prepara la Base de Datos
Primero, abre tu MySQL (Workbench, XAMPP, o el que uses) y crea la base de datos vacía ejecutando esto:
```sql
CREATE DATABASE gestion_eventos;
