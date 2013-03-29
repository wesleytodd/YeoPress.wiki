There are only a few basic steps required to setup a WordPress site using YeoPress:

1. Install software: Apache/Nginx, PHP, MySql, Node.js
2. Setup MySQL Database and User
3. Install Yeoman toolset
4. Install YeoPress
5. Run YeoPress
6. Self-Actualization

YeoPress can be run on your personal computer or a remote development server.  To get your environment setup, I would reccoment following a dedicated tutorial on setting up a server on your platform.  There are too many variations to cover here, but the gist is that you need some variation of LAMP/MAMP/WAMP setup before you can run WordPress.  If you are working locally, remember to [add a hosts file entry](http://en.wikipedia.org/wiki/Hosts_(file)) for your local url. One of these guides might help:

- [Installing WordPress Locally on Your Mac With MAMP](http://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP)
- [First Moments with MAMP](http://css-tricks.com/video-screencasts/86-mamp/)
- [Easy 5 Minute WordPress Installation on Windows](http://codex.wordpress.org/Installing_WordPress#Easy_5_Minute_WordPress_Installation_on_Windows)
- I am sure there are better resources out there for getting a server setup, so any suggestions are welcome!

Installing Node.js is simple, just [download the installer for your platform](http://nodejs.org/download/), and run it.  Or, if you are on Linux (and you aren't asking how stupid I think you are), [go here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager).

Once you have your software installed, you need to create a database for WordPress to use.  This can be done with [PHPMyAdmin](http://www.phpmyadmin.net/home_page/index.php), [Navicat](http://www.navicat.com/) or any other database administraion software.  Be sure to keep track of the username, password and database name for when you run YeoPress.  More information on how to setup a database for WordPress can be [found here](http://codex.wordpress.org/Installing_WordPress#Step_2:_Create_the_Database_and_a_User).

Now that you have everything installed for WordPress and Node you can install Yeoman (run this on the command line):

	$ npm install -g yo grunt bower

This will download and install all the global node packages you need to run YeoPress.  After that completes, you need to install YeoPress in the directory you wany to install WordPress into.  To do that, change directory into that directory and run `npm install generator-wordpress`:

	$ cd /path/to/your/server/root
	$ npm install generator-wordpress

No you are ready to achieve Self-Actualization, run:

	$ yo wordpress

**WH-BAM.....WORDPRESS.....SASS......REQUIRE.JS......LIVERELOAD.......**

