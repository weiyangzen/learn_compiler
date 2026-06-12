# Research: sources/gcc/libgm2/libm2min/Makefile.in

## Purpose
This file is the automake-generated build script for the minimal Modula-2 runtime library `libm2min`. It turns the compact source definition from `Makefile.am` into concrete configured rules for compiling and linking the library.

## Important APIs/data structures
- Object inventory: `am__objects_1`, `am_libm2min_la_OBJECTS`, `libm2min_la_OBJECTS`.
- Build templates: `LTCOMPILE`, `LINK`.
- Configure substitutions and conditionals: `@ENABLE_DARWIN_AT_RPATH_TRUE@`, `@CC@`, `@LIBTOOL@`, `@GM2_FOR_TARGET@` after full configure processing.
- Standard automake dependency/installation support variables.

## Control flow
After configuration, make reads this file to compile `M2RTS.mod`, `SYSTEM.mod`, and `libc.c`, then link them into `libm2min.la`. Automake helper logic manages dependency files, verbosity, install directories, and regeneration sensitivity to changes in configure inputs. Because the library has a small source set, the project-specific part of the file is mainly the compact object list and the configured path/tool variables.

## Dependencies
- Generated from `Makefile.am` by automake 1.15.1.
- Consumes configure-time substitutions from `configure.ac`.
- Uses standard automake scripts like `depcomp` and `mkinstalldirs`.

## Integration points
- Implements the configured build path for the minimal runtime described in `Makefile.am`.
- Encodes the exact object naming for `libc.c` as `libm2min_la-libc.lo`.
- Depends on the same generated `SYSTEM.def` and multilib install variables supplied by the surrounding build system.

## Risks
- As with the other `Makefile.in` files, manual edits are not stable.
- A stale generated file can obscure changes made only in `Makefile.am`.
- Because this runtime is intentionally minimal, build success here does not imply feature completeness elsewhere.

## Test/build signals
- Successful configure substitution and creation of `libm2min_la_OBJECTS` indicate the generated build script is coherent.
- A clean build should produce `libm2min.la` from the three expected objects.
- Regeneration from automake should reproduce the same narrow object set.
