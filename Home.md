# Password Manager for AuthMe

PWAM enhances the safety and convenience of managing passwords on servers that utilize the AuthMe or similar plugins.

It reduces the risks associated with reusing the same password on multiple servers.

### How does it work?

PWAM augments commands which typically require password inputs.

When you use the */register* or */changepassword* command, PWAM suggests a securely generated password with 12 alphanumeric characters by default.

For the */login* command, PWAM will automatically suggest your existing password if it has been previously saved.

If you enter your own password when using mentioned commands, the password currently saved for that server in the PWAM database will be updated.

PWAM suggests the password in a masked form, e.g., `12***`, ensuring that the password remains confidential.

PWAM uses Command Data packets ([see wiki.vg](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Command_Data)) to identify applicable commands. If such data is not available, PWAM will register all known commands to cover potential needs, though they may not be recognized by the server.

All passwords stored in a local SQLite database located in your Minecraft directory (`pwam.db`).

## Installation

PWAM can be [installed from Modrinth](https://modrinth.com/mod/pwam/versions).

If you use the launcher with built-in mod manager (like PolyMC, Prism Launcher or derivatives), it will install all necessary dependencies for you.

Alternatively, you can download PWAM [from the GitHub](https://github.com/turikhay/passwordmanager-for-authme/releases). Make sure to use `-ALL-` distribution, because it contains all the dependencies in case they are lost and no longer available for download.

## Managing the passwords

If you need to correct a mistake, or simply manage your passwords, you can use the */pwam* command.

* Listing Passwords: `/pwam list [server/@here] [username/@allusers]`. Use this to view the passwords associated with a specific server or username.
* Setting Passwords: `/pwam set <password>`. This command allows you to update a password for the current server, if it doesn't match the actual one.

You can also use the command in singleplayer mode to make adjustments if you're unable to do so directly on the server. Unfortunately, there is no GUI available at the moment.