# THOR Plugins

This organisation hosts THOR plugins, which are extensions to the THOR malware scanner.

Plugins allow users to extend THOR's functionality by adding custom features.

**Start here: [THOR plugin guide](https://thor-plugins.github.io)**. It explains how plugins work, walks you through your first one and lists the existing plugins.

## Using plugins

Plugins are distributed as ZIP files and placed in the `plugins/` directory of your THOR installation. Each ZIP file is treated as a separate plugin.
See [existing plugins](https://thor-plugins.github.io/#plugins) for an overview.

> **Warning**: Plugins contain executable code that is run by THOR. Only use plugins from trusted sources.

## Writing plugins

1. Build a small working plugin with the [tutorial](https://thor-plugins.github.io/#first).
2. Create a repository for your own plugin from the [template](https://github.com/thor-plugins/template).
3. Look up details in the [reference](https://thor-plugins.github.io/#reference) or in the [THOR Plugin Interface](https://github.com/NextronSystems/thor-plugin).
