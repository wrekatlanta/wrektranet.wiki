## System Dependencies

Make sure you have Ruby 2, Rails 4, node.js (or some JS runtime), and MySQL installed. If not, follow one of the below!

### Mac OS X
1. [Follow this, skipping SQLite and stopping once you've installed Rails.](http://www.createdbypete.com/articles/ruby-on-rails-development-setup-for-mac-osx/)
2. [Install MySQL](http://madebyhoundstooth.com/blog/install-mysql-on-mountain-lion-with-homebrew/).
3. Install **node.js**: `brew install node`

### Windows

Can someone help me out here?

### Linux

You're using Linux, surely you can figure it out!

### Vagrant

What is [Vagrant](http://vagrantup.com)? It's a headless (no UI), virtual development environment. You can run Vagrant in [VirtualBox](http://virtualbox.org) on pretty much any machine, so this is a good option if you want to skip the OS-specific stuff.

1. Install Vagrant and VirtualBox.
2. `git clone https://github.com/amaia/rails-starter-box` - this is a Rails starter box for Vagrant that's configured to install most things you'll need.
3. `cd rails-starter-box`
4. `git submodule init`
5. `git submodule update`
6. `git clone git@github.com:wrekatlanta/wrektranet-new.git`
7. Run `vagrant up` to set up the virtual machine.
8. Run `vagrant ssh` to ssh into your virtual machine.
9. Upgrade to Ruby 2.0 by running: `rvm install 2.0.0 && rvm --default use 2.0.0`
11. Install nodejs as a JavaScript runtime: `sudo apt-get install nodejs`
13. `cd /vagrant/wrektranet-new` to get to the project directory.

## Dependencies

1. `bundle` to install all the dependencies for this project.

## Database (with Vagrant-specific instructions)

1. Copy `config/database.yml.example` to `config/database.yml`.
2. `sudo -u postgres psql` (Vagrant)
3. `\password vagrant` (Vagrant)
4. Change the password for user *vagrant* in PostgreSQL. (Vagrant)
5. Add username and password under `development` and `test` in `config/database.yml`.
6. Add `host: localhost` under `development` and `test`.
7. Add `template: template0` under `development` and `test`.

## Database

1. Copy `config/database.yml.example` to `config/database.yml`.
2. Set a `username` and `password` if necessary.

The Rails Vagrant box might have a username and password. Try looking it up or looking through its source. Someone should udpate this if they figure it out.

Now you can run the commands to set the database up (creating it, loading the database schema, setting up the separate testing database):

```bash
bundle exec rake db:create:all
bundle exec rake db:schema:load
bundle exec rake db:test:prepare
```

### Seed
1. Copy `config/application.yml.example` to `config/application.yml`.
2. Run `bundle exec rake db:seed`

Start the app with `rails server` or `rails s` and you are good to go, but I recommend running `guard` to watch for updates to tests and changes that require restarting the server.

Go to `localhost:3000` to see the app. You can login with `gpb@wrek.org` and `password`.

## Help, I've run into some issues!

google it first pls, put FAQs below if you think it's helpful.