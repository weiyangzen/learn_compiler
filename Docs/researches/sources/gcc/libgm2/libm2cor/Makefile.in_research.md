# Research: sources/gcc/libgm2/libm2cor/Makefile.in

## Purpose
This is the generated automake output for `libm2cor`. It expands the higher-level intent from `Makefile.am` into concrete make rules, dependency plumbing, libtool invocation templates, and configure-time substitutions needed for an actual build.

## Important APIs/data structures
- Generated object lists such as `am__objects_1` and `am_libm2cor_la_OBJECTS`.
- Standard automake/libtool command templates: `LTCOMPILE`, `LTCXXCOMPILE`, `LINK`, `CXXLINK`.
- Configure substitution placeholders: `@BUILD_CORLIB_TRUE@`, `@ENABLE_DARWIN_AT_RPATH_TRUE@`, `@CC@`, `@CXX@`, `@LIBTOOL@`.
- Install and dependency machinery: `am__installdirs`, `depcomp`, `DIST_COMMON`, `CONFIG_HEADER`.

## Control flow
At generation time, automake translated conditional blocks from `Makefile.am` into prefixed assignments guarded by `@BUILD_CORLIB_TRUE@`. During execution, GNU make reads this file, expands the configured tool variables, compiles the source/object graph, and links `libm2cor.la` with the generated rpath and version-info settings. The generated helper macros also manage dependency files, verbose/non-verbose output modes, installation directory creation, and rebuild sensitivity to `configure.ac` and macro files.

## Dependencies
- Generated from `Makefile.am` by automake 1.15.1.
- Consumes `configure` substitutions from `configure.ac`.
- Relies on standard automake support scripts such as `depcomp` and `mkinstalldirs`.

## Integration points
- Sits between the GCC build system and the local `libm2cor` sources; top-level make invokes this configured file, not `Makefile.am`.
- References `configure.ac` in `am__aclocal_m4_deps`, so edits to the configure layer propagate here after regeneration.
- Materializes the same `libm2cor.la` source inventory seen in the hand-written automake file.

## Risks
- As a generated file, manual edits are fragile and likely to be overwritten.
- Divergence between `Makefile.am` and a stale checked-in `Makefile.in` can confuse debugging, especially if autoreconf is not rerun.
- The file is large and mostly boilerplate, which obscures the few project-specific settings that actually matter.

## Test/build signals
- If configure completed correctly, placeholders such as `@CC@` and `@host@` should be fully substituted in the produced `Makefile`.
- Successful compilation of `Executive.lo`, `SYSTEM.lo`, `TimerHandler.lo`, and `KeyBoardLEDs.lo` is a direct signal that the object graph encoded here is valid.
- Regeneration with automake should preserve the project-specific library/source lists while refreshing boilerplate sections.
