# Research: sources/gcc/libstdc++-v3/src/c++11/Makefile.in

## Purpose
Generated automake output for the C++11 runtime subdirectory. It turns the declarative source lists and special rules from `Makefile.am` into concrete build commands used by `make`.

## Important APIs/data structures
- Expanded configure conditionals like `@ENABLE_DUAL_ABI_TRUE@`, `@ENABLE_EXTERN_TEMPLATE_TRUE@`, and `@GLIBCXX_HOSTED_TRUE@`.
- Concrete `libc__11convenience_la_SOURCES` assignment and `LTCXXCOMPILE`/`CXXLINK` commands.
- Generated noinst-library maintenance targets for `libc++11convenience.la`.

## Control flow
- Materializes the hosted/freestanding source split and the dual-ABI/extern-template expansions.
- Preserves special rebuild dependencies for `cow-*` wrappers and other instantiation units.
- Uses generated compile rules to inject `-fchar8_t` for `codecvt.cc` and related locale files.
- Emits install, clean, tag, and dependency-regeneration rules that the build system executes directly.

## Dependencies
- Generated from `src/c++11/Makefile.am`, configure output, and automake support files.
- Depends on libtool, the top-level configure state, and source symlink rules for host-specific files.

## Integration points
- This makefile is the concrete build entry point for the listed C++11 source files.
- Its resulting `libc++11convenience.la` is linked by the parent `src/Makefile`.

## Risks
- Like any generated makefile, direct edits are non-authoritative and will be overwritten.
- Conditional expansion can hide why a file is or is not present in a specific build, especially for dual-ABI configurations.
- Object rule drift between `.am` and `.in` is a signal of stale generated files.

## Test/build signals
- Successful compilation of the explicitly listed object rules, especially `codecvt.lo`, is the immediate build signal.
- Regeneration hooks for `Makefile.in` show the intended maintenance path: modify `Makefile.am`, then rerun automake/configure.
