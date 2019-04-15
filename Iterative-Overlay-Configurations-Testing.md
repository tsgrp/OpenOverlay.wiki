This wiki will describe how to quickly test iterations of OpenOveraly configurations. It assumes, your IDE has imported the OpenOverlay project already and it's error free.

# Running it in an IDE (Eclipse)
1. Open the file `FileSystemOverlayer`.
2. Open the "Run Configurations..." menu while on the open file. It should automatically create a new `Java Apoplication` run configuration settings, if not create one and name it after the file.
3. Set up the following tabs accordingly:

* Main
The main class should point to `FileSystemOverlayer`
![](https://imgur.com/00jJunD.jpg)

* Arguments
The arguments supplied to this class should look like this: `[inputfilename] [outputfilename] [key1],[key2],...,[keyN] [value1],[value2],...,[valueN]` where each `key` and `value` supplied will act like an attribute on the document to be used to evaluate if an overlay will be applied or not. 
![](https://i.imgur.com/yBpvPdU.jpg)

* Classpath
The classpath should contain jars and configuration files to run this program. The OpenOverlay project should contain all the jars needed to run this program. The configuration files supplied should be the same ones as those found in the deployed version of OpenOverlay, so I suggest just using the "Advanced..." option to add external folders and choose all folders that contain the configuration files for OC, specifically `openoverlay-spring-config.xml` and `oc-overlay-config.xml` since these are used to instantiate the overlay configuration
![](https://i.imgur.com/uzegIFC.jpg)

4. You should be able to run or debug using these run configuration in Eclipse.