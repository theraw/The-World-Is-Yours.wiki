This script does not have any kind of check example if a package is missing whole installation can go wrong!

If this happen please scroll up and see what went wrong.. then if something is missing just install it and rerun the script (if script was around the end you better reinstall your vps because dirs configs are created and script cannot replace them!)

**So this script has been tested in :** `Ovh Servers, Hetzner Servers, DopeHosting Servers.`

Servers has been with minimal packages. However script by himself will install most of packages. So lets start.

Everytime when you get a new vps (fresh installation) you need to update/upgrade your packages after this a reboot is needed!
```bash
apt-get update; apt-get upgrade -y; apt-get dist-upgrade -y; apt-get autoremove -y
```

Install git and make sure that your system is in supported distros!.
```bash
apt-get update; apt-get install git -y; lsb_release -a
```

Clone repo and start installation.
```bash
sudo -i; cd ~/
git clone https://github.com/theraw/The-World-Is-Yours.git nginx
cd nginx/; chmod +x *
./install
```

