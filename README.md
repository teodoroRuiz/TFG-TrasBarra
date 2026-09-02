# TrasBarra

**Gestión de negocios de hostelería, pensada para el propietario, no para la barra.**

Este es mi Trabajo de Fin de Grado en Ingeniería Informática (Universidad Pablo de Olavide). No es un TPV ni gestiona comandas: es la herramienta que abrirías al final del día (o desde casa) para saber cómo va tu negocio de verdad — qué se está agotando en el almacén, qué facturas tienes pendientes, quién trabaja mañana, y qué proveedores te están costando más de lo que deberían.

La idea nació de una carencia bastante concreta: hay software excelente para cobrar y tomar comandas, pero muy poco pensado específicamente para la gestión interna de un bar o restaurante desde el punto de vista de quien lo dirige.

## Qué hace

- **Inventario** con alertas automáticas cuando algo baja de stock mínimo
- **Proveedores**, con historial de compras por cada uno
- **Facturas**, con cálculo automático de IVA y seguimiento de pendientes/vencidas
- **Personal**, con turnos y disponibilidad de cada empleado
- **Agenda**, para eventos y tareas del negocio
- **Estadísticas**, con tendencias de gasto y alertas si algo se dispara
- Soporte para varios negocios desde una misma cuenta, con datos completamente aislados entre ellos
- Tres roles (Propietario, Encargado, Empleado), cada uno viendo solo lo que le corresponde

## Cómo está hecho

| | |
|---|---|
| Frontend | React 19 + Vite + Tailwind 4 |
| Backend | ASP.NET Core 8 + Entity Framework Core 8 |
| Base de datos | PostgreSQL 16 |
| Autenticación | JWT + BCrypt |
| Despliegue | Railway |

Nada exótico a propósito. React lo elegí para aprenderlo de verdad en un proyecto con peso real, mientras que ASP.NET Core y PostgreSQL ya los conocía y me dejaban centrar la energía en diseñar bien el sistema en vez de pelearme con un lenguaje nuevo a la vez.

## Verlo funcionando

- App: **https://trasbarra.up.railway.app**
- API: **https://tfg-trasbarra-production.up.railway.app**

Está desplegado de verdad, no es una maqueta. Puedes registrarte y crear tu propio negocio de prueba.

## Ponerlo en marcha en tu máquina

Necesitas .NET SDK 8, Node.js 22 y PostgreSQL 16.

```bash
# Backend
cd Backend
dotnet ef database update
dotnet run

# Frontend (en otra terminal)
cd Frontend
npm install
npm run dev
```

Variables de entorno que te hacen falta (mira `appsettings.Development.json` y el `.env` de ejemplo):

- `ConnectionStrings:DefaultConnection`
- `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`
- `Cors:AllowedOrigins`
- `VITE_API_URL`

## Estructura

```
Backend/    API en ASP.NET Core
Frontend/   SPA en React
```

## Lo que sé que le falta

Ningún proyecto sale perfecto al primer intento, y prefiero decirlo aquí a que lo descubras tú:

- Los documentos adjuntos a las facturas no sobreviven a un redespliegue (almacenamiento efímero en el entorno actual)
- El inicio de sesión se ralentiza notablemente con mucha carga simultánea, por el coste (intencionado) de verificar contraseñas con BCrypt
- Tres pantallas no llegan al nivel de accesibilidad que me había propuesto, sobre todo por contraste de color
- No hay pruebas automatizadas todavía, solo manuales

Todo esto está documentado con más detalle, incluidas las causas, en la Memoria del proyecto.

## Documentación

La Memoria completa (planificación, análisis, diseño, pruebas y conclusiones) y el Manual de Usuario están en `/documentacion`.

## Autor

**Teodoro Ruiz Rodríguez**
TFG — Grado en Ingeniería Informática en Sistemas de Información
Universidad Pablo de Olavide
Tutor: Norberto Díaz Díaz

---

*Proyecto académico, 2026.*
