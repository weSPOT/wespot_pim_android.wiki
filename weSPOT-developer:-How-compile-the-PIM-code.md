# Step 1: fetch from git

If you want to start to developed further the Personal Inquiry Manager you have to clone the project using the following command: 

`git clone git@github.com:weSPOT/pim_android.git`

After you have cloned it, enter the folder and then pull from the repository the latest changes with:

`git pull origin`

# Step 2: Import into your IDE (e.g. android studio)

Once you have the project on your laptop/computer, you need to import it into your favourite IDE. For the example we will use IntelliJ.

The build.gradle file defines the structure of the project and uses maven to collect the dependencies. Therefor use the IDE option to create a project from existing sources.

# Step 3: define a project flavour

The standard package name is "net.wespot.pim". When publishing your own version of the PIM to google play, you cannot use this existing package name. In order to define a new package one can use project flavours in the gradle file. Eg:

    productFlavors {
        myPIM {
            applicationId "org.example.myPIM"
    
        }
        wespot {
            applicationId "net.wespot.pim"
        }
    }
 