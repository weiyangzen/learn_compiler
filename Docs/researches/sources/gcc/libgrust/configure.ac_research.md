# Research: sources/gcc/libgrust/configure.ac

## Purpose
Top-level Autoconf script for the `libgrust` subtree that configures toolchain probes, install directories, multilib behavior, and the subordinate makefiles for `libformat_parser` and `libproc_macro_internal`.

## Important APIs/Data Structures
Defines configuration variables such as `toolexecdir`, `toolexeclibdir`, `version_specific_libs`, and the `TARGET_LIBRARY` conditional; relies on GCC macros like `GCC_NO_EXECUTABLES`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_CET_FLAGS`, and `GCC_TOPLEV_SUBDIRS`.

## Control Flow
Initialization runs through canonical host and target detection, tool discovery, libtool setup, version-specific runtime-lib selection, install-path computation, then emits Makefiles including a custom postprocess step for generated `libproc_macro_internal/Makefile` files.

## Dependencies
Depends on Autoconf, Automake, Libtool, GCC `config/*.m4` macros, and the surrounding GCC build environment.

## Integration Points
Integrates `libgrust` into the GCC multi-lib build by exporting install paths, target aliases, and generating the child makefiles that drive Rust and C++ bridge compilation.

## Risks
The script is highly build-system specific; wrong multilib or cross-host assumptions can install artifacts into the wrong runtime directory, and the custom `sed` rewrite for sub-Makefiles is fragile.

## Test/Build Signals
Build signals are explicit tool checks for C, C++, assembler, archiver, and libtool, plus generated outputs for `libformat_parser/Makefile` and `libproc_macro_internal/Makefile`; there are no runtime tests here.
