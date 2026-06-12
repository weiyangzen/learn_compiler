# Research: sources/gcc/libgomp/acinclude.m4

## Purpose
This file defines custom Autoconf macros used to configure libgomp. It probes compiler/linker features, manages enable/disable options, and decides whether versioned shared-library symbol handling is available and safe.

## Important APIs/data structures
- Feature checks: `LIBGOMP_CHECK_SYNC_BUILTINS`, `LIBGOMP_CHECK_ATTRIBUTE_DLLEXPORT`, `LIBGOMP_CHECK_ATTRIBUTE_ALIAS`.
- Option helper macro `LIBGOMP_ENABLE`.
- Linker capability probe `LIBGOMP_CHECK_LINKER_FEATURES`.
- Symbol-versioning policy macro `LIBGOMP_ENABLE_SYMVERS`.
- Autoconf side effects: `AC_DEFINE`, `AC_SUBST`, `AM_CONDITIONAL`, cached variables such as `libgomp_cv_have_sync_builtins`, `libgomp_gnu_ld_version`, `enable_symvers`.

## Control flow
Each macro runs during `configure`, not at runtime. The file first defines small compile/link probes for compiler builtins and attributes. `LIBGOMP_CHECK_LINKER_FEATURES` then determines whether GNU ld is in use, whether it is gold/mold/Wild, extracts a normalized linker version, and conditionally enables section-garbage-collection and linker optimization flags. `LIBGOMP_ENABLE_SYMVERS` interprets `--enable-symvers`, checks for shared `libgcc_s`, validates linker/runtime support, enables GNU or Sun style symbol versioning when possible, and sets Automake conditionals plus preprocessor defines.

## Dependencies
- Autoconf, Automake, libtool macros, and GCC top-level config m4 includes.
- Host compiler/linker behavior, especially `ld --version`, `.symver`, and `-shared-libgcc`.
- Shell utilities like `grep`, `sed`, and `awk` used during configure.

## Integration points
- Feeds configure results consumed by `Makefile.am`/`Makefile.in`, especially around `SECTION_LDFLAGS`, `OPT_LDFLAGS`, and version-script conditionals.
- Determines preprocessor defines used inside libgomp sources for attribute and symbol-versioning support.

## Risks
- Configure-time linker detection is heuristic and can misclassify unusual toolchains or wrappers.
- Versioned shared-library support depends on a chain of compiler, assembler, linker, and runtime-loader features; failures here can surface late.
- The macros use older Autoconf idioms like `AC_TRY_LINK`/`AC_TRY_COMPILE`, so future toolchain modernization may require updates.

## Test/build signals
- This file is a build-configuration control point rather than runtime code.
- Its outputs are visible downstream in generated makefiles, configure headers, and conditional library version-script rules.
- Successful configuration is confirmed indirectly by whether libgomp builds shared libraries with the expected symbol/versioning behavior.
