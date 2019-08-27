[line]: https://i.imgur.com/b2sJ9Z9.png

<br>

# Tabla de contenidos 
- [Introducción](#introducción)<br><br>
- [Protocolos de enrutamiento](#protocolos-de-enrutamiento)<br><br>
- [Fortaleza de los Algoritmos](#fortaleza-de-los-algoritmos)<br><br>
- [Implementación de los Algoritmos](#implementación-de-los-algoritmos)<br><br>
- [Ejemplos con Packet Tracer](#ejemplos-con-packet-tracer)<br><br>
- [Referencias](##referencias)<br><br>

<a name="#introducción"/>
<a name="protocolos-de-enrutamiento"/>
<a name="fortaleza-de-los-algoritmos"/>
<a name="implementación-de-los-algoritmos"/>
<a name="ejemplos-con-packet-tracer"/>
<a name="referencias"/>

***
![line]
***

# Introducción

Esta wikipage fue realizada con fines informativas para lograr brindar conocimientos básicos sobre redes y enrutamientos.
<br> Entre los temas puntuales que se tratarán en esta wiki : 
1. Protocolo OSPF
2. Protocolo IGRP
3. Fortaleza de los algoritmos.
4. Ejemplos de implementación para cada algoritmos.
5. Ejemplo de Packet Tracer para cada algoritmo.
6. Referencias.

Todo este trabajo de investigación fue realizado gracias a la colaboración de los siguientes estudiantes:
- Wilfred Alberto Alvarado Maltez
- Marco Vinicio Esquivel Vargas
- Héctor Luis Castro Herrera

<blockquote>
    Se harán uso de referencias en formato APA para el trabajo en cuestión.
</blockquote>

***
![line]
***

# Protocolos de enrutamiento

 Colocar pequeña descripción de que es enrutamiento aca , y mencionar brevemente los protoccolos
 MARCO ... recordar referencia APA
## Protocolo OSPF
Info

## Protocolo IGRP
Info

Esta es la manera en que se coloca un código, especificando su lenguaje primero
```python
s = "Python syntax highlighting"
print s
```

***
![line]
***

# Fortaleza de los Algoritmos
  HECTOR (ventajas, seguridad) ... recordar referencia APA
### Protocolo OSPF
Fortalezas

### Protocolo IGRP
Fortalezas

***
![line]
***

# Implementación de los Algoritmos
 
## Protocolo OSPF
De acuerdo a la referencia 1 :v, para lograr crear y mantener una estructura de enrutamiento válida, es necesario seguir la siguiente estructura a continuación: <br><br>
**1. Establecer adyacencia entre los vecinos:** Los enrutadores presentes para OSPF deben de mantener una adyacencia con sus vecinos para así lograr mantener una comunicación y envío de información. Cada enrutador enviará paquetes Hello para determinar si existen interfaces habilitadas para OSPF, y así hallar vecinos en los enlaces. Si hay algún vecino presente, se realizara la conexión de adyancencia entre vecinos. <br><br>
**2. Intercambio de anuncios de estado de enlace:** Luego de realizar el proceso de adyacencias, los enrutadores intercambiarán anuncios de estado de enlace (LSA). Estos estados de enlaces contendrán la información del estado y costo de cada enlace conectado directamente. Y el proceso d envíos de LSA se repetirá hasta que todos los enrutadores se halles "inundados" con dichas inforamciones.<br><br>
**3. Crear la tabla de topología:** Con base a los LSA recibidos en los enrutadores, se generará una tabla de topología(LSDB). Esta tabla generada contendrá toda la información referida sobre la topología de la red, y es sumamente necesario que todos los enrutadores posean la misma información en sus LSDB.<br><br>
**4. Ejecutar el algoritmo SPF:** Los enrutadores ejecutarán el algoritmo SPF y a continuación crearse el árbol SPF.<br><br>
**4. Crear la tabla de enrutamiento:** De acuerdo al árbol SPF, generado en el paso anterior, las mejores rutas obtenidas se insertarán en la tabla de enrutamiento. De este modo las decisiones de enrutamiento se tomarán de acuerdo a las entradas de dicha tabla de enrutamiento.<br><br>

## Protocolo IGRP
En base a información tomada de la referencia 2 :v con base al protocolo IGRP, se menciona que lo que se requiere para que funcione un modelo en IGRP es que todos los enrutadores utilicen el mismo número AS. AS se refiere a un número asignado a una empresa u organización registra en la red. <br>
Para realizar la configuración de IGRP se hace uso de un comando de configuración global y a continuación ejecutar 4 comandos de red que coincidirán con las interefaces habilitadas para usar IGRP. <br>
El IGRP hace uso de una métrica calculada de acuerdo al ancho de banda, el retraso, la carga y la confiabilidad. El retraso y el ancho de banda no son valores medidos, sino que se configuran a través de los subcomandos de interfaz. Los enrutadores habilitados con IGRP deben enviar toda o parte de su tabla de enrutamiento en un mensaje de actualización de enrutamiento, a intervalos de 90 segundos y a cada uno de sus enrutadores vecinos. Estas actualizaciones periódicas se realizan con el fin de hallar nuevos enrutadores (destinos) o detectar fallas.<br><br>

***
![line]
***

# Ejemplos con Packet Tracer
WILFRED
### Protocolo OSPF
PT

### Protocolo IGRP
PT


***
![line] 
***
# Referencias
Usando APA (ahorita esta sin apa :v)

1. Implementing Cisco IP Routing (ROUTE) Foundation Learning Guide: (CCNP ROUTE 300-101).By Diane Teare, Bob Vachon, Rick Graziani. Published Jan 15, 2015 by Cisco Press. Part of the Foundation Learning Guides series.
2. https://www.learncisco.net/courses/ccna/part-6-rip-igrp-and-static-routes/rip-and-igrp.html
3. 
4. 







