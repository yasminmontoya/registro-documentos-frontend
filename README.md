# Registro de documentos: frontend

Prueba técnica para InnClod: el frontend en Angular para registrar documentos. Consume la API de [registro-documentos](https://github.com/yasminmontoya/registro-documentos), desplegada en Railway.

## Funcionalidades

- Lista de documentos con el nombre de su tipo y proceso.
- Ver el detalle de un documento.
- Registrar y actualizar documentos, con validaciones, listas desplegables para tipo y proceso, y campo de texto largo para el contenido.
- Eliminar documentos con confirmación (SweetAlert2).

## Tecnologías

Angular 16 · TypeScript · RxJS · SweetAlert2

## Estructura

```
src/app/
├── components/   lista, detalle, registrar y actualizar documento
├── models/       Documento, Tipo y Proceso
└── services/     Servicios que llaman a la API
```

## Cómo ejecutarlo

```bash
npm install
npx ng serve
```

Abre `http://localhost:4200/`. Para usar tu propio backend, cambia la URL de la API en `src/app/services/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
