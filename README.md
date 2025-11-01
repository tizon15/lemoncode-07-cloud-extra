# Ejercicio EXTRA del modulo 07 Cloud

En este ejercicio vamos a ver la forma de subir a la plataforma [Render](https://render.com/) por medio de [Docker](https://www.docker.com/)

Para ello hemos copiado el proyecto del modulo06-rest-api [Ejercicio1](https://github.com/tizon15/lemoncode_master/edit/master/modulo06-rest-api/Ejercicio1)

Y un server mínimo con express para poner los ficheros estaticos del build

---
### Render con static files

Lo primero es empezar en la rama *master*

Y lo que tenemos que hacer es `npm install` para poder compilar el proyecto

`npm run build` para compilar el proyecto y que se nos genere el directorio `dist`

Una vez tenemos esto, pasamos este directorio a una nueva rama `render-static`

Quitamos del `.gitignore` el directorio dist

`git checkout -b render-static` para cambiarnos a la rama `render-static` con todo el contenido, y ahora eliminamos todo menos el directorio `dist`

Una vez hecho esto, `git add .` para añadir los ficheros. `git commit -m "adding the dist folde"` para hacer el commit, y `git push origin render-static` para subirlos a nuestro repo

Cuando tengamos esto, solo tenemos que configurar el `Render workspace` para que acceda a nuestro repo y coja la carpeta `./dist` para desplegarlo

Podemos visualizar nuestro proyecto en esta URL https://lemoncode-07-cloud-extra-011u.onrender.com/#/characters

---

### Render con Docker

En esta opción la tarea principal es subir los ficheros estáticos a un servidor Render con Docker

Para ello lo que hemos hecho es, crear un fichero `Dockerfile` en nuestra rama `master`

Para poder probar que la configuracion del docker funciona antes de subir los ficheros a Render podemos probarlo localmente

Con un `docker build -t lab-07-cloud-ext:1` creamos nuestra imagen con el nombre `lab-07-cloud-ext` y la version `latest`

Una vez sabemos que esto funciona, lo único que tenemos que hacer es subir los ficheros a nuestro repository y configurar el Render

En este caso es un WebService, con docker y añadimos el repo y su configuracion

Para visualizarlo, solo hay que ir a la URL https://lemoncode-07-cloud-extra.onrender.com/




