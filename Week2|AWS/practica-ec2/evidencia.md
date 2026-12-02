## Parte 3: Security Group
Muestra las reglas del security group.
![alt text](image.png)

## Parte 4: Lanzar la instancia
Consulta su IP pública y anótala.
![alt text](image-1.png)

## Parte 5: Probar el servidor web
Espera dos minutos y abre http://<ip> en el navegador.
![alt text](image-2.png)

## Parte 6: Entrar y probar el rol
Dentro de la instancia, pregunta con qué identidad trabaja:
![alt text](image-3.png)

Dentro de la instancia, muestra el contenido de reporte.txt desde tu bucket.
![alt text](image-4.png)

Dentro de la instancia, intenta listar el contenido del bucket.
![alt text](image-5.png)

Dentro de la instancia, intenta listar los usuarios de IAM.
![alt text](image-6.png)

## Parte 7: Estados de la instancia
Compara la IP nueva con la del paso 16.
![alt text](image-7.png)

La IP cambió porque antes era `77.114.3.178` y ahora es `3.19.29.10`.

Lista las instancias y confirma que ninguna está en `running` ni `stopped`.
![alt text](image-8.png)

## Preguntas de reflexión

### En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?
**R//** Cuando lanzamos la instancia, le indicamos qué perfil de instancia o rol de IAM queremos que tenga asociada, y AWS le entrega credenciales temporales automáticamente a través del servicio de metadatos de la instancia.

### ¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?
**R//** Porque el puerto 80 (HTTP) sirve tráfico web público pensado para que cualquier usuario pueda ver la página o aplicación desde internet, mientras que el puerto 22 (SSH) abre acceso administrativo a la terminal del servidor. Exponer el puerto 22 a todo internet (0.0.0.0/0) aumenta mucho el riesgo de intentos de intrusión o ataques de fuerza bruta, por lo que conviene restringirlo solo a las IP autorizadas (como la propia).

### La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?
**R//** Se decidió en las políticas de IAM asociadas al rol de la instancia (y en las políticas del bucket, si aplica), donde solo se concedió permiso de lectura sobre el objeto `reporte.txt` y no permiso para listar el contenido del bucket (`s3:ListBucket`).

### ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?
**R//** Porque al detener (`stop`) y volver a iniciar (`start`) la instancia, AWS libera la IP pública dinámica y asigna una nueva disponible al encenderla. En un sitio web real, esto provocaría que el dominio o el DNS apunten a una dirección desactualizada, dejando el sitio inaccesible para los usuarios hasta actualizar la IP (a menos que se use una Elastic IP o un balanceador de carga).

### EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?
**R//** En esta actividad, mi responsabilidad fue configurar los ajustes de seguridad (como el Security Group), el sistema operativo, el almacenamiento, el acceso y los permisos aplicados. La responsabilidad de AWS como IaaS fue proveer y mantener la infraestructura física subyacente: energía, climatización, hardware, espacio físico y red base.

### Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?
**R//** Tendría que montar una infraestructura *on-premise*, comprando todo el hardware necesario (servidores, discos, equipos de red, UPS/respaldo eléctrico y climatización), rentar un espacio adecuado y encargarme de la instalación, seguridad física, mantenimiento y administración de redes y sistemas.