1-	Create your First RESTFull Webswervice.

1.1	- Create a New Java Project Web project (Taanayel_lesfermes) 
          [[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/1.png|alt=octocat]]

1.2	 
 		Click on next 
 [[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/2.png|alt=octocat]]

Make sure that you checked the checkbox to Generate web.xml is created.



 
1-2 Create packages
 
[[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/3.png|alt=octocat]]

Create these 2 packages  magic.srv.Temperature, magic.cls.Temperature so your project will be this format :
 [[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/4.png|alt=octocat]]

 
You also need to create the 2 class SiteTemeprature and TemperatureAPI,

 [[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/5.png|alt=octocat]]

1.3	Download the project from this link https://github.com/t-g-tannous/Taanayel_les_fermes

Once the project is downloaded, you need to copy the Jar files  inside the lib folder from this directory 
“Taanayel_lesfermes\Taanayel_lesfermes\WebContent\WEB-INF\lib”.

Then put them inside the project that you created in the previous steps

[[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/6.png|alt=octocat]]

 

Then you have to replace the content of the web.xml inside the project with the web.xml from the project you already download it from GitHub “Taanayel_lesfermes\Taanayel_lesfermes\WebContent\WEB-INF”. Don’t forget to replace the java code of the 2 classes SiteTemeprature and TemperatureAPI , you will find the content under this location “Taanayel_lesfermes\Taanayel_lesfermes\src\magic”.

Code Description

We are using  @Path("/taanayelTempService") to specify the name of the WS, in our case it will be taanayelTempService

We add annotation @Get to specify if we are getting data, we can have @POST or @PUT.
And we use @Produces("application/json") to specify that the return value of this method is in JSON format.

            1.5 Testing the Webservice
 
You need to run you Webserver in my case this is the link 

You just need to put the port number that you are using.

And this is the response of the Web service
 
[[https://github.com/t-g-tannous/Taanayel_les_fermes/blob/master/Taanayel_lesfermes/Documentation/7.png|alt=octocat]]

I did an example on how to call this web service from an html page you will find it under this directory “Taanayel_lesfermes\Client Demo\ GetTemperature.html”
You need to modify the html file line 16 to put your server name and the correct port, then run the html file. 

NB: Pay attention if you are using the html file on the server directly, you will get A CORS problem .

Reference: “https://sites.google.com/a/isae.edu.lb/create-ws-rest-tomcat/”
