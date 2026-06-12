# Research: sources/linux/scripts/gcc-plugins/Makefile

## Purpose
This Makefile builds GCC plugin shared objects for the kernel host build and generates the private randomization seed header for the randstruct plugin.

## Important APIs/data structures
- `GCC_PLUGIN` supplies selected plugin `.so` targets.
- `randomize_layout_seed.h` is generated from `scripts/basic/randstruct.seed`.
- `plugin_cxxflags` includes GCC plugin headers, kernel compiler version, plugin version, object dir, and C++ flags disabling RTTI/exceptions.
- `plugin-single`, `plugin-multi`, and `plugin-objs` classify one-file and multi-file plugins.

## Control flow
The Makefile first declares the seed-header rule, then expands plugin target lists. Single-file plugins compile directly from `.c` to `.so`; multi-file plugins compile objects then link a shared object. It also touches `include/generated/gcc-plugins.h` after plugin targets are ready.

## Dependencies
It depends on Kbuild host build machinery, `HOSTCXX`, GCC plugin headers found via `$(CC) -print-file-name=plugin`, generated randstruct seed input, and kernel include paths.

## Integration points
Kbuild includes this file when GCC plugins are enabled. Plugin `.so` files become compiler plugin arguments for later kernel compilation.

## Risks
The generated randstruct seed must remain private because it determines randomized structure layouts. GCC plugin APIs are version-sensitive, so host compiler/plugin include mismatches can break compilation.

## Test/build signals
Signals include `SEEDHDR` generation, successful `HOSTCXX` shared-object builds, dependency files for plugin sources, and creation of `include/generated/gcc-plugins.h`.
