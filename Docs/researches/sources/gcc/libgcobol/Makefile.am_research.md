# Research: sources/gcc/libgcobol/Makefile.am

## Purpose
This Automake file defines how `libgcobol` is built, linked, installed, and conditionally enabled inside the GCC tree. It is the packaging/build recipe for the COBOL runtime library rather than runtime logic itself.

## Important APIs/Data Structures
- Build guard: `if BUILD_LIBGCOBOL`.
- Main outputs: `toolexeclib_LTLIBRARIES = libgcobol.la` and `toolexeclib_DATA = libgcobol.spec`.
- Source list: `libgcobol_la_SOURCES` enumerates the C++ runtime implementation files plus POSIX shim files.
- Installed copybook/UDF headers are listed in `nobase_libsubinclude_HEADERS`.
- Flags and link settings are defined in `AM_CPPFLAGS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `libgcobol_la_LDFLAGS`, and `libgcobol_la_DEPENDENCIES`.

## Control Flow
- Automake evaluates GCC version variables from `BASE-VER`, then, if `BUILD_LIBGCOBOL` is true, emits rules for compiling sources and installing runtime artifacts under a GCC-versioned `cobol` subdirectory.
- The library links as C++ (`libgcobol_la_LINK = $(CXXLINK)`) and pulls in `libxml2`, quad-precision support, iconv, and any Darwin-specific rpath adjustments.
- Header/copybook installation mirrors subdirectory structure because `nobase_` is used.

## Dependencies
- Depends on configure substitutions like `@get_gcc_base_ver@`, `LIBXML2_CPPFLAGS`, `LIBXML2_LIBS`, `LIBQUADLIB`, `LTLIBICONV`, and `LIBGCOBOL_VERSION`.
- Requires Automake/libtool conventions and GCC top-level make variables.

## Integration Points
- Integrates libgcobol into GCC’s target library build/install flow.
- Exposes runtime copybooks/UDFs to installed consumers under the GCC target/version tree.

## Risks
- Because this is new “de novo” build glue, path/version/install-layout mistakes would surface as packaging failures rather than compile errors.
- Link dependencies are nontrivial; misconfigured `libxml2`, quadmath, or iconv settings can break the library late in the build.

## Test/Build Signals
- Primary signals are successful `automake`/`configure` regeneration, clean target-library builds with `BUILD_LIBGCOBOL` both enabled and disabled, and correct installation of `libgcobol.la`, `libgcobol.spec`, and the declared COBOL support files.
