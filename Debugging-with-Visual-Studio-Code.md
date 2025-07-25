Debugging PHP with xdebug adds some overhead, so it's off by default.  But it's very easy to turn it back on.

## Container setup
Perform these steps from within the container

### Web Apps
1. `phpenmod -s apache2 xdebug`
2. `service apache2 reload`

## VS Code Setup.
1. Open your project in Visual Studio Code
   - You probably do NOT want to open your clone of this repository.
   - Unless, of course, you've placed your project in a copy of this repository. 🙂
2. Install the [`PHP Debug` extension](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug).
   - You want the one from xdebug.org.
   - Here's [the extension marketplace link](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug)
3. Click the debug symbol on the left sidebar (the "play" icon with a bug on it).
4. Click the "create a launch.json file" link.
   1. Select PHP.
   2. Select "PHP: Listen for Xdebug" from the list.
   3. Add a `pathMappings` property to point the root of your web site to the corresponding directory in your project.
      - If the root of your web site is in the container as `/var/www/my-project`
      - And the web files in your project are in the `./docroot` sub-directory,
      - Your pathMappings would look like this:
        ```json
        "pathMappings": {
            "/var/www/my-project": "${workspaceFolder}/docroot"
        }
        ```

An example launch.json might look like this:

```json
{
   "version": "0.2.0",
    "configurations": [
        
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,
            "pathMappings": {
                "/var/www/my-project": "${workspaceFolder}/docroot"
            },
        }
    ]
}
```