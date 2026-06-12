# Research: sources/gcc/libgm2/libm2iso/Makefile.in

## Purpose
This is the automake-generated build script for `libm2iso`. It converts the declarative source and flag lists from `Makefile.am` into concrete object graphs, conditional expansions, dependency tracking, and libtool commands used by the configured GCC build.

## Important APIs/data structures
- Generated object aggregations: `am__objects_1`, `am_libm2iso_la_OBJECTS`, `libm2iso_la_OBJECTS`.
- Conditional expansions: `@BUILD_ISOLIB_TRUE@`, `@ENABLE_DARWIN_AT_RPATH_TRUE@`.
- Standard build templates: `COMPILE`, `LTCOMPILE`, `LTCXXCOMPILE`, `LINK`, `CXXLINK`.
- Configuration/dependency lists: `am__aclocal_m4_deps`, `am__configure_deps`, `DIST_COMMON`, `CONFIG_HEADER`.

## Control flow
After `configure` substitutes toolchain and platform variables, make uses this file to decide which `libm2iso` sources to compile and how to link them. The generated object lists explicitly include every ISO module and the native wrappers, including the special `libm2iso_la-wrapsock.lo` naming that automake uses for the C source. Boilerplate helper macros manage verbose output, dependency files, installation directory creation, and rebuild triggers when `configure.ac` or `Makefile.am` changes.

## Dependencies
- Generated from `Makefile.am` by automake 1.15.1.
- Consumes configured tool and path substitutions from `configure`.
- Relies on standard automake helper scripts and libtool.

## Integration points
- The GCC build invokes this layer rather than the hand-authored `.am` file.
- Encodes the definitive configured object set for the native wrappers analyzed in this work item.
- Binds `libm2iso` back to `configure.ac` through the dependency lists used for regeneration.

## Risks
- Manual edits are not durable because regeneration overwrites them.
- The generated file is the real execution path during builds, so stale regeneration can hide or preserve behavior unintentionally.
- Debugging object naming can be non-obvious because automake rewrites some source-derived names, as seen with `wrapsock`.

## Test/build signals
- Successful substitution of `@...@` placeholders is the first signal that configuration succeeded.
- A correct build should create object files for all entries in `am_libm2iso_la_OBJECTS` and then link `libm2iso.la`.
- Regenerating from `Makefile.am` should preserve the project-specific object inventory and conditional flags.
