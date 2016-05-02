

There are three editions of Java. Standard Edition (SE), Enterprise Edition(EE),  and Micro Edition(ME). None of the code in CRCL works with or requires Java ME. Most of the code only requires Java SE. The Vaadin Web-Server uses Java EE, but maven will automatically download an implementation of Java EE (either Jetty or Tomcat )  when needed. Java EE depends on Java SE. It is assumed most users of CLRL Java tools will only need to download Java SE. However if you plan to work on the Vaadin Web-Server you will probably want the version of Netbeans or Eclipse that includes Enterprise Edition support.

There are two types of Java SE installations. The Java Runtime Environment(JRE) and Java Developers Kit(JDK).
The JRE allows non developers to run Java programs. The JDK includes or depends on the JRE and adds a number of
additional tools needed for building, debugging and monitoring Java programs. Although some CRCL Java tools could be used with Java 7 or only the JRE, installing the Java 8 JDK is recommended.

You may wish to check that you already have the Java 8 JDK installed.
Run the command:
    
    javac -version

It should return something like:

    javac 1.8.0_66
    
There are a number of ways to install Java 8 on Ubuntu Linux.

  * Download from Oracle's Web Site.
  * apt-get install  package.

After installing one should probably set some environment variables so the installation can be found.

# apt-get package

If you have sudo apt-get privileges you can install either openjdk  or the oracle-java8-installer package. This has the advantage that dependencies of the package can be tracked and updates performed in the same way as all the other Ubuntu packages. It has the disadvantage that it can not be done on systems where you lack the appropriate privileges and it is also not as easy to keep multiple versions for testing. It is also easier to install an up-to-date version of Netbeans at the same time if one downloads from Oracle's web-site, rather than using the apt-get packages. 

openjdk-8-jdk package is available for Ubuntu 15.10 (wily), and Ubuntu 16.04 (xenial) but not available for Ubuntu 14.04 (trusty) or Ubuntu 12.04 (precise). 

To install:

    sudo apt-get install openjdk-8-jdk

You will want to set the environment variable JAVA_HOME to either /usr/lib/jvm/java-8-openjdk-i386 or
/usr/lib/jvm/java-8-openjdk-amd64 depending on whether you have a 32 or 64 bit system.

oracle-java-8-installer package is available for all versions of Ubuntu after 9.10 but requires a PPA be installed first.

To install:

    sudo add-apt-repository ppa:webupd8team/java -y
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
    sudo apt-get install oracle-java8-set-default
    
You will want to set the environment variable JAVA_HOME to /usr/lib/jvm/java-8-oracle/. 

# Download from Oracle's Web Site.

If you do not have sudo apt-get privileges on your system you can download a tar.gz file to extract to any directory you have write-permission for such as your home directory. 

1. Go to [Java SE Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Click either the Java Download, or the Netbeans with JDK 8 button.
3. Click the "Accept the License" button.
4. Download the appropriate file. (See below for more info.)
5. Extract the files with tar -xzf. (eg  `tar -xzf ~/Downloads/jdk-8u92-linux-i586.tar.gz` ) or run the installer script if you chose the Netbeans with JDK option ( eg  `sh ~/Downloads/jdk-8u91-nb-8_1-linux-i586.sh` ).

Note: There may be multiple versions on the web-site. (Currently updates 91 and 92 are both listed.) Either version should be fine for CRLC tools. 

If you have a 32-bit system you will want an archive ending with `-linux-i586.tar.gz`. If you have a 64-bit system then you may still be able to use the version for 32-bit systems but will probably want the archive ending in `-linux-x64.tar.gz`. If you want direct interoperability between Java and C/C++ compiler then either both must be 64-bit or both must be 32 bit.

# Environment Variables

Some tools use the JAVA_HOME environment variable to find the java installation while some commands may rely on finding the programs on the PATH.

Append the following to the .bashrc file in your home directory, with JAVA_HOME appropriate for your installation.

      export JAVA_HOME=/home/shackle/jdk1.8.0_92;
      export PATH="${JAVA_HOME}/bin:${PATH}";

Save the file and use the following to check that it is set correctly.

     . ~/.bashrc
     which javac
     javac -version
     "${JAVA_HOME}/bin/javac" -version
     which java
     java -version

This should produce something like this:

    shackle@shackle-desktop:~$ . ~/.bashrc
    shackle@shackle-desktop:~$ which javac
    /home/shackle/jdk1.8.0_92//bin/javac
    shackle@shackle-desktop:~$ javac -version
    javac 1.8.0_92
    shackle@shackle-desktop:~$ "${JAVA_HOME}/bin/javac" -version
    javac 1.8.0_92
    shackle@shackle-desktop:~$ 
    shackle@shackle-desktop:~$ which java
    /home/shackle/jdk1.8.0_92//bin/java
    shackle@shackle-desktop:~$ java -version
    java version "1.8.0_92"
    Java(TM) SE Runtime Environment (build 1.8.0_92-b14)
    Java HotSpot(TM) Server VM (build 25.92-b14, mixed mode)






