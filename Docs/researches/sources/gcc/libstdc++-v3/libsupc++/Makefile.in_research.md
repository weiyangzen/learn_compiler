# Research: sources/gcc/libstdc++-v3/libsupc++/Makefile.in

## Purpose
This generated Automake file materializes the configured build rules for `libsupc++`, expanding `Makefile.am` into concrete targets, object lists, install steps, and substituted toolchain variables.

## Important APIs/data structures
- Generated target metadata such as `subdir = libsupc++`, `LTLIBRARIES`, `HEADERS`, and `SOURCES`.
- Expanded object lists: `am__objects_1`, optional hosted `am__objects_2`, optional VTV `am__objects_3`.
- Configured source/library variables mirroring `Makefile.am`, including `toolexeclib_LTLIBRARIES`, `noinst_LTLIBRARIES`, `std_HEADERS`, `bits_HEADERS`, `sources`, `libsupc___la_SOURCES`, and `libsupc__convenience_la_SOURCES`.
- Concrete install/uninstall targets such as `install-toolexeclibLTLIBRARIES`, `install-stdHEADERS`, `install-bitsHEADERS`, and their uninstall counterparts.
- Toolchain/configuration substitutions: `CC`, `CXX`, `LIBTOOL`, `CFLAGS`, `CXXFLAGS`, `TOPLEVEL_INCLUDES`, `EH_POOL_FLAGS`, and many others.

## Control flow
- Generated rules assemble object files into `libsupc++.la` and `libsupc++convenience.la`.
- Standard `install-*` targets are wired so `install-data-am` installs headers and `install-exec-am` installs the tool-exec library.
- The custom rules from `Makefile.am` survive generation for `cp-demangle.c`, `atomicity.cc`, compile steps, and header installation.
- Conditionals already resolved by Automake/configure determine whether hosted and VTV object groups participate.

## Dependencies
- Generated from `Makefile.am` by Automake 1.15.1 and parameterized by configure substitutions.
- Depends on the broader GCC/libstdc++ configuration system, libtool, and make.

## Integration points
- This is the build artifact consumed directly by `make` in configured trees.
- It mirrors the higher-level intent from `Makefile.am` while embedding configuration-specific values and dependency lists.

## Risks
- As a generated file, manual edits are brittle and should normally be made in `Makefile.am` instead.
- Large substitution surface means misconfigured configure variables can break compile, link, or install stages in non-obvious ways.

## Test/build signals
- Successful `configure` plus `make` execution is the key signal for correctness.
- Presence of concrete install and library targets confirms the generated file still reflects the intended dual-library build model from `Makefile.am`.
