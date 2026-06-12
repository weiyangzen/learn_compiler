# Research: sources/gcc/libgomp/aclocal.m4

## Purpose
This generated `aclocal.m4` bundles the Automake/Autoconf macros that libgomp's configure logic depends on, plus project-local `m4_include` hooks for GCC-specific probes such as futex, TLS, visibility, plugin support, and CPU counting.

## Important APIs/Data Structures
Key macros are `AM_INIT_AUTOMAKE`, `_AM_DEPENDENCIES`, `AM_SANITY_CHECK`, `AM_MAKE_INCLUDE`, `AM_SILENT_RULES`, and the trailing `m4_include` list for `../config/*.m4` and `acinclude.m4`. The "data model" is macro expansion state rather than C data structures.

## Control Flow
`configure.ac` expansion pulls in `AM_INIT_AUTOMAKE`, which in turn requires compiler, install, dependency-tracking, and sanity-check macros. Many helpers cache probe results, emit substitutions, and register `AC_CONFIG_COMMANDS_PRE` callbacks before `configure` is materialized.

## Dependencies
It depends on Autoconf 2.69-era macro semantics, Automake 1.15.1, Libtool support files, and GCC's custom `config/*.m4` fragments included at the end of the file.

## Integration Points
This file sits on the build-system path between `configure.ac` and the generated `configure` script. The included custom macros are where libgomp-specific platform feature detection enters the build.

## Risks
Because it is generated, manual edits are fragile and version skew matters: the file warns if a different Autoconf version is used. Broken or stale included macros can silently change dependency tracking, plugin probing, or platform capability detection.

## Test/Build Signals
The strongest signals are successful `autoreconf`/`configure` runs, correct dependency-generation behavior, and the presence of included GCC macro files like `futex.m4` and `tls.m4`. The top banner explicitly says it was generated automatically by `aclocal 1.15.1`.
