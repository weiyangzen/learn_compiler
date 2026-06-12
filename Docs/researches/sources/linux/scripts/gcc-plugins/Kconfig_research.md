# Research: sources/linux/scripts/gcc-plugins/Kconfig

## Purpose
This Kconfig fragment exposes kernel GCC plugin support and the latent entropy plugin option. It gates plugin configuration on architecture support, GCC as the compiler, and presence of GCC plugin headers.

## Important APIs/data structures
- `HAVE_GCC_PLUGINS` is selected by architectures that support GCC plugins.
- `GCC_PLUGINS` is a menuconfig depending on `HAVE_GCC_PLUGINS`, `CC_IS_GCC`, and `$(CC) -print-file-name=plugin` containing `include/plugin-version.h`.
- `GCC_PLUGIN_LATENT_ENTROPY` enables entropy instrumentation.

## Control flow
Kconfig evaluates dependencies first. If `GCC_PLUGINS` is visible/enabled, nested plugin options are parsed, currently including latent entropy in this file.

## Dependencies
It depends on Kconfig shell functions, a GCC-compatible compiler, and the plugin include directory. Documentation referenced by help text lives outside this file.

## Integration points
The selected symbols drive Kbuild variables that choose plugin `.so` targets and compiler flags. The dummy GCC tool in this work item intentionally satisfies the `plugin-version.h` dependency for configuration-only use.

## Risks
Compiler probing can hide options when the configuration host differs from the build host. Enabling plugin symbols without a real plugin-capable GCC will fail at build time.

## Test/build signals
Signals include correct menu visibility under real GCC, hidden plugin menu under non-GCC compilers, and successful plugin build when `CONFIG_GCC_PLUGINS=y`.
