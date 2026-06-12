# Research: sources/gcc/libphobos/src/Makefile.am

## Purpose
This Automake source defines how the Phobos standard library itself is built, linked with druntime, and installed, with special handling for druntime-only builds.

## Important APIs/data structures
- Core variables: `D_EXTRA_DFLAGS`, `AM_DFLAGS`, `ALL_PHOBOS_INSTALL_DSOURCES`, `ALL_PHOBOS_SOURCES`.
- Primary target: `libgphobos.la`, plus installed `libgphobos.spec`.
- Conditionals: `ENABLE_DARWIN_AT_RPATH`, `ENABLE_LIBDRUNTIME_ONLY`.

## Control flow
- Establishes common D compiler flags and include paths that point at both the current source tree and local druntime headers.
- Builds `libgphobos.la` from `PHOBOS_DSOURCES`, linking in `../libdruntime/libgdruntime_convenience.la` and, unless druntime-only mode is active, zlib support through `$(LIBZ)`.
- Installs Phobos module sources into `$(gdc_include_dir)` with a custom `install-data-local` loop.
- Uses an empty `PHOBOS_DSOURCES` set when `ENABLE_LIBDRUNTIME_ONLY` is true, effectively suppressing standard library compilation while still allowing druntime integration.

## Dependencies
- Includes `$(top_srcdir)/d_rules.am`.
- Consumes configure substitutions such as `libtool_VERSION`, `LIBZ`, and the various compiler/link flags.
- Depends on druntime’s convenience library and generated `libgphobos.spec`.

## Integration points
- This is the handwritten source for the Phobos half of the build, complementing druntime’s Makefile.
- Its source list enumerates the standard library modules shipped to GDC users and installed as headers/modules.

## Risks
- The source list is large and generator-maintained, so manual edits can drift from the source-generation scripts.
- Druntime-only mode changes library semantics significantly; downstream packaging must not assume `libgphobos.la` always contains the standard library.
- The custom install loop has the same generated-vs-source-tree path sensitivity as druntime’s install logic.

## Test/build signals
- `ENABLE_LIBDRUNTIME_ONLY` is the major build signal: it determines whether this Makefile builds a real standard library or only participates minimally.
- Explicit dependency on `libgphobos.spec` shows linker/spec file generation is part of the normal build contract.
