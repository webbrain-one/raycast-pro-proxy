# Proxy de Raycast Pro

Este proyecto es un worker de Cloudflare que actúa como un proxy para Raycast e integra con OpenAI.

## Estructura del proyecto

- `src/index.js`: El punto de entrada principal de la aplicación.
- `package.json`: Define las dependencias y scripts del proyecto.
- `wrangler.toml`: Archivo de configuración para el worker de Cloudflare.
- `.gitignore`: Especifica los archivos y directorios que Git debe ignorar.

## Configuración

1. Clona el repositorio.
2. Ejecuta `npm install` para instalar las dependencias.
3. Configura tus variables de entorno en el archivo `wrangler.toml`.
4. OPENAI_API_BASE es la URL base para la API de OpenAI.
5. OPENAI_API_KEY es la clave de la API para la API de OpenAI.
6. kv_namespaces es la lista de espacios de nombres de clave-valor que el worker usará. Puedes crear estos espacios de nombres en el panel de Cloudflare. El worker utiliza estos espacios de nombres para almacenar los datos de los usuarios. Los espacios de nombres deben crearse con la siguiente configuración:
	 - Título: `RAYCAST_PRO_PROXY`
- stash override [raycast.stoverride](raycast.stoverride)

## Desarrollo

Para iniciar el servidor de desarrollo, ejecuta `npm run dev`.

## Implementación

Para implementar la aplicación, ejecuta `npm run deploy`.

## Dependencias

- `wrangler`: La herramienta de línea de comandos para Cloudflare Workers.
- `cloudflare-worker-request-data`: Una utilidad para trabajar con datos de solicitud en Cloudflare Workers.
- `openai`: El cliente oficial de la API de OpenAI.
- `reflare`: Una biblioteca para construir aplicaciones web reactivas.

## Contribución

Las contribuciones son bienvenidas. Por favor, abre un problema o envía una solicitud de extracción.

## Licencia

Este proyecto está licenciado bajo la Licencia MIT.
