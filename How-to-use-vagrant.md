### The version of all software in vagrant

* CentOS 7
* Apache 2.4.6
* MySQL 5.7
* PHP 7.0.33
 
## Install required software in advance

 * Install Virtual Box https://www.virtualbox.org/
 * Install Vagrant http://www.vagrantup.com/
 * Install soft Git-Bash https://git-scm.com/downloads


## How to setup vagrant from laravel box
### 0. Before we start...
There are some **definitions** that we need to remember until the final steps of this guide. If it's the first time you are here, please read it, thanks!
#### 0.1 Vagrant
**What is vagrant?**
- Vagrant is a tool to build, manage and interact with virtual machine. It's help us - the developers - easy to communicate with virtual machine environment.

**Why virtual machine? Why vagrant?**
- Virtual machine is the way to make sure you and your colleagues are developing on the same environment. Imagine some of us are using Windows, some Mac, some Linux, there should be different. A small difference now can be disaster in future. 
- What we do with that virtual machine? We will install software that make our projects - websites - running. They are
     +  CentOS 7
     +  Apache 2.4.6
     +  MySQL 5.7
     +  PHP 7.0.33
     + ...
- Not only make webs running, we can play with virtual machine in high level, remoting to it, upgrade our system, uninstall PHP 5.3.3, and install PHP 7.0,... if we need, if project expect.
- In other words, your environment now and production server are same, if client want to change/add/delete something on production, we can try it first at our local.
- Dont be worry, Vagrant help us to create a virtual machine environment fast, moreover, we can communicate with that virtual machine easily. We can start it, remote it, terminate it using some lines of command.

#### 0.2 Environments
- Working with vagrant is about switching between environments, let's called
    + **Host** environment: is your **main** operating system (OS - Windows/OSX) and
    + **Guest** environment: the **virtual machine** OS (CentOS 6.6)
- In below guide, there are many commands, to make sure the command work well, we need to stand on right environment. This wiki will always notice it for you.
- Ex. 
> (Host) $ cd /path/to/vagrant <br>

  This means you need to run $ cd /path/to/vagrant on Host environment

> (Guest) sudo rm -rf /var/www/html/laravel<br>

  This means you need to run $ sudo rm -rf /var/www/html/laravel Guest environment

#### 0.3 Host environment Folder (Directory) structure
- Now, we have 2 folders:  
**vagrant**: contain box file which have vagrant config to build and manage virtual machince (ex: D:\vagrant\ )  
**project**: contain your source code (ex: D:\project \ )  
- Please create these 2 folders in your Host environment, **remember to create them separately, no folder is child of the other**
- Please put laravel.box to /path/to/vagrant also
- In below steps, when you see
    + /path/to/vagrant - it means the path to **vagrant** folder you just created 
    + /path/to/project - it means the path to **project** folder you just created


- That's all defs. Let's install our environment -->

### 1. Add laravel box into your box list.
- Move your laravel.box file into /path/to/vagrant
Open Git-Bash and change dir into your /path/to/vagrant
```
(Host) $ cd /path/to/vagrant
```

```
(Host) $ vagrant box add laravel /path/to/vagrant/laravel.box
```

> You can check current box list in your environment using the command below.
>
> (Host) $ vagrant box list

### 2. Initialize laravel box.

Make new directory for laravel vagrant

```
(Host) $ mkdir /Path/to/vagrant/laravel
(Host) $ cd /Path/to/vagrant/laravel
```

Then init it.

```
(Host) $ vagrant init laravel
```



Then Vagrantfile is generated automatically in the directory.

### 3. Configure Vagrantfile

- Network configuration

```
(Host) $ vi Vagrantfile
```

```
# config.vm.network "private_network", ip: "192.168.33.10"
↓
config.vm.network "private_network", ip: "192.168.33.10"
```

- **sync folder configuration** enable to synchronize the source code in local with the code in vagrant

First, you need to delete current code in vagrant.

```
(Host) $ vagrant up
(Host) $ vagrant ssh
You now log in to Guest environment
(Guest) $ sudo rm -rf /var/www/html/laravel
$ exit
You now back to Host environment
```

After that, put your source code in /path/to/project/laravel folder  

Then edit Vagrant file

```
(Host) $ vi Vagrantfile
```

```
# config.vm.synced_folder "../data", "/vagrant_data"
↓
config.vm.synced_folder "/path/to/project/laravel", "/var/www/html/laravel"
```
> Ex.  config.vm.synced_folder "D:/project/laravel", "/var/www/html/laravel"

```
(Host) $ vagrant reload
```
- Now everytime `vagrant up` and you change (Host)'s code, (Guest)'s code will be change also, and vice-versa.<br>
**Please make sure all your source file is child of "/var/www/html/laravel" directory, To check**
```
(Host) $ vagrant ssh
(Guest) $ ls -l /var/www/html/laravel
```
**If there are sub-directories like below, it's ok**<br>
`app` <br>
`boostrap`<br>
`config`<br>
`database`<br>
`public`<br>
`...`<br>
### 4. Configure Vhost
For Windows, edit C:\Windows\System32\drivers\etc\hosts
Add this line to bottom of file
```
192.168.33.10 laravel.test
```

### 5. Check result
Open Browser and type laravel.test. If laravel default web displayed, it's done.


### 6. Access to Mysql using HeidiSQL
- HeidiSQL is a tool help us to access mysql easily
- First, download it https://www.heidisql.com/download.php 
- Edit ssh username and password 
```
(Host) $ vi Vagrantfile
```
Add these like to End of File (before `end`)
```
  config.ssh.username = "vagrant"
  config.ssh.password = "vagrant"
```
Reload vagrant
```
(Host) $ vagrant reload
```
- Open HeidiSQL -> Press New button
- Look at Settings tab
    + Change `Network type` to `MySQL (SSH Tunnel)`
    + `User`: `root`
    + `Password`: `root`
[![Screenshot from Gyazo](https://gyazo.com/47bb8ba9fd0cab0c1667e7a153eb34ee/raw)](https://gyazo.com/47bb8ba9fd0cab0c1667e7a153eb34ee)
- Move to tab `SSH tunnel`
    + Click on the link `Download plink.exe`
    + Download and install plink 
    + Back to HeidiSQL, in `plink.exe location` browse your `plink.exe` you just installed
    + In `SSH host + port` type the ip you config in Vagrantfile (ex. 192.168.33.10) port `22`
    + `Username`: `vagrant`
    + `Pasword`: `vagrant`
- In Left Side Bar, edit your `Session name` by right click on `Session name` 
[![Screenshot from Gyazo](https://gyazo.com/81203492cfd30d5e427f934694defcf4/raw)](https://gyazo.com/81203492cfd30d5e427f934694defcf4)
- After all, `Save` it and `Open`
- If no error shown, you will see something like
[![Screenshot from Gyazo](https://gyazo.com/946e87912c72e5b9d0991d3266483c53/raw)](https://gyazo.com/946e87912c72e5b9d0991d3266483c53)
### 7. Regular uses of vagrant command
- first, change dir to vagrant directory
```
Ex.
(Host) $ cd /d/vagrant/laravel
```
- When you start coding, start it: `vagrant up`
- When you stop coding, stop it: `vagrant halt`
- When you wanna restart virtual machine: `vagrant reload`
- When you wanna access virtual machine: `vagrant ssh`

### 8. What if i have some new projects? What if i dont wanna use Laravel.test?
Well, It's ok. 
- If you have a new project that run on same environment

```
     +  CentOS 7
     +  Apache 2.4.6
     +  MySQL 5.7
     +  PHP 7.0.33
     + ...
``` 
-
     + Clone your code from git first
     + Open your Vagrantfile
     + Add this line

```
config.vm.synced_folder "/path/to/new/project", "/path/to/new/project/virtual_machine"
```
-
     + Then do `vagrant reload`
     + Config vhost for new project

```
(Host) $ vagrant ssh
(Guest) $ sudo su 
(Guest) # vi /etc/httpd/conf.d/vhost.conf
```
-
     + Add these line at bottom

```
<VirtualHost *:80>
  ServerName your.vhost.domain.name
  DocumentRoot "/path/to/new/project/virtual_machine/public"
  <Directory "/path/to/new/project/virtual_machine/public">
    Options +Indexes +Includes +FollowSymLinks +MultiViews
    Allow from all
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
```
-
    + EX.

```
<VirtualHost *:80>
  ServerName local.laravel.tj
  DocumentRoot "/var/www/html/laravel_new/public"
  <Directory "/var/www/html/laravel_new/public">
    Options +Indexes +Includes +FollowSymLinks +MultiViews
    Allow from all
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>

```
-
    + restart apache
```
# systemctl restart httpd
```

- If you dont wanna use `laravel.test`, do same as above
```
(Host) $ vagrant ssh
(Guest) $ sudo su 
(Guest) $ vi /etc/httpd/conf.d/vhost.conf
```
-
    + Then change `laravel.test` to whatever you want and restart apache
```
# systemctl restart httpd
```







