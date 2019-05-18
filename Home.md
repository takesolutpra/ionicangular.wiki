Bienvenido a al curso básico de IONIC

En este curso encontrara una implementación completa de los componentes de una aplicación para usarla en su propio proyecto.

**Ionic Native**

Ionic Native es una biblioteca de complementos e integraciones de Cordova que facilitan la adición de funciones nativas a cualquier aplicación de Ionic

https://ionicframework.com/docs/native

**Almacenamiento**
El almacenamiento es una forma fácil de almacenar pares clave / valor y objetos JSON. El almacenamiento utiliza una variedad de motores de almacenamiento debajo, seleccionando el mejor disponible según la plataforma.

https://ionicframework.com/docs/building/storage

Uso

Primero, si desea usar SQLite, instale el complemento cordova-sqlite-storage:

ionic cordova plugin add cordova-sqlite-storage

A continuación, instale el paquete (viene por defecto para las aplicaciones Ionic> Ionic V1):

npm install --save @ionic/storage

**In App Browser**
https://ionicframework.com/docs/native/in-app-browser

**Mapas**

Preparación para integrar un mapa a la aplicación

Ejemplo de coordenadas:
Latitud 40.73151796986687
Longitud: -74.06087294062502

1 Crear la pagina de mapas e incluirla en el menu
2 Ingresar a https://www.mapbox.com/ y registrarse para obtener un token para consultar mapas
3 Ir a la sección account
4 Seleccionar opción web
5 Utilizar Mapbox CDN
6 Copiar las librerias en el index.html al final de la sección <head>

<script src='https://api.mapbox.com/mapbox-gl-js/v0.54.0/mapbox-gl.js'></script>
<link href='https://api.mapbox.com/mapbox-gl-js/v0.54.0/mapbox-gl.css' rel='stylesheet' />
7 Copiar el código que muestra el mapa en el page mapa
8 Modificar el html del page con: <div id='map' style='width: 400px; height: 300px;'></div>
9 Ajustar el archivo ts como sigue:

import { Component, OnInit, AfterViewInit } from '@angular/core';

declare var mapboxgl: any;

@Component({
  selector: 'app-mapa',
  templateUrl: './mapa.page.html',
  styleUrls: ['./mapa.page.scss'],
})
export class MapaPage implements OnInit, AfterViewInit {

  constructor() { }

  ngOnInit() {
  }

  ngAfterViewInit() {
    mapboxgl.accessToken = 'pk.eyJ1IjoiamloZW5hb3IiLCJhIjoiY2p2dGRybDhtMXJ4dTQ5cWxuZmttY2V0aiJ9.1oFdNA-RnSjGNXWKO_gVYQ';
    const map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/mapbox/streets-v11'
    });
  }
}

10 para marcar un sitio: https://docs.mapbox.com/mapbox-gl-js/example/drag-a-marker/

10 pagina de tipos de mapas: https://www.mapbox.com/install/js/cdn-complete/
 y crear un token que incluya los scopes: todos los public scopes