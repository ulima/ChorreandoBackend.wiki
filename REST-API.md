/login
 POST

/momentos  
 * GET:  
  * queryParameters:   
  * /{idUsuario} : Código de usuario del cual se listarán los momentos.  
  * response:  
   ```
   {  
    "msgStatus" : "OK",  
    "msgError" : ""  
    "momentos" : [   
     {  
      "idMomento": 1,  
      "lugar" : "jockey plaza",  
      "fecha" : "12/12/2015",  
      "urlImagen" : "http://www.google.com/imagen",  
      "latitud": 212342341,  
      "longitud" 234234234  
     },  
     {  
      "idMomento": 2,  
      "lugar" : "lugar 2",  
      "fecha" : "12/12/2015",  
      "urlImagen" : "http://www.google.com/imagen2",  
      "latitud": 212342341,  
      "longitud" 234234234  
     }  
    ]  
   }  
   ```
 * POST  
  * request:  
    * foto: una imagen del momento  
    * idUsuario: código del usuario que realiza la publicación  
    * lugar: lugar ingresado por el usuario  
    * fecha: fecha de realizada la publicación  
    * latitud:  latitud del lugar
    * longitud: longitud del lugar 
   * response:  
   ```
   {  
    "msgStatus" : "OK",  
    "msgError" : ""  
   }  
   ```

/amigos  