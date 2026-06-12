# Research: sources/linux/scripts/Makefile.gcc-plugins

## Purpose
`Makefile.gcc-plugins` configures GCC plugin flags and exports plugin build lists.

## Important APIs/data structures
It defines `gcc-plugin-*`, `gcc-plugin-cflags-*`, `GCC_PLUGINS_CFLAGS`, `GCC_PLUGIN`, `DISABLE_LATENT_ENTROPY_PLUGIN`, and includes plugin names such as `latent_entropy_plugin.so`, `randomize_layout_plugin.so`, and `stackleak_plugin.so`.

## Control flow
The fragment collects enabled plugin flags, exports disable flags for specific instrumentation, appends all plugin flags to `KBUILD_CFLAGS`, and exports the plugin list for the gcc-plugins subdirectory build.

## Dependencies
It depends on GCC plugin support, plugin shared objects built under `scripts/gcc-plugins`, and configuration symbols.

## Integration points
Compiler command lines inherit `GCC_PLUGINS_CFLAGS`, while plugin build rules consume `GCC_PLUGIN`.

## Risks
Plugin availability and compiler ABI compatibility are common failure points. Some plugins are enabled in other fragments but still must be listed here for building.

## Test/build signals
Compile commands should include `-fplugin=...` flags and the gcc-plugins directory should build all enabled shared objects.
