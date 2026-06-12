# Research: sources/linux/scripts/dummy-tools/dummy-plugin-dir/include/plugin-version.h

## Purpose
This empty header exists so the dummy GCC toolchain can satisfy Kconfig's GCC plugin availability test. `scripts/dummy-tools/gcc -print-file-name=plugin` points at `dummy-plugin-dir`, and Kconfig checks for `include/plugin-version.h` below that directory.

## Important APIs/data structures
There are no declarations or macros. The file's path and existence are the interface.

## Control flow
There is no runtime control flow.

## Dependencies
The file depends only on consumers probing for it by pathname. It is paired with the dummy `gcc` script in this work item.

## Integration points
It integrates with `scripts/gcc-plugins/Kconfig`, where `GCC_PLUGINS` depends on the compiler's plugin include directory containing `plugin-version.h`.

## Risks
Because it is empty, it cannot support real plugin compilation. Its purpose is probe satisfaction during broad configuration generation, not building functional GCC plugins.

## Test/build signals
The expected signal is `scripts/dummy-tools/gcc -print-file-name=plugin` returning a directory where `include/plugin-version.h` exists, making the Kconfig `test -e` dependency true.
