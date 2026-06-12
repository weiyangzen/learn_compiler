# Research: sources/gcc/libgm2/configure.ac

## Purpose
This autoconf input defines how `libgm2` is configured inside the GCC tree. It establishes multilib installation paths, host/target handling, feature probes for OS headers and libc calls, and the preprocessor feature macros that later gate the runtime wrapper code in `libm2cor`, `libm2iso`, `libm2log`, `libm2min`, and `libm2pim`.

## Important APIs/data structures
- Autoconf/automake entry points: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADER`, `AM_INIT_AUTOMAKE`, `AC_SUBST`.
- GCC/libstdc++-specific macros: `AM_ENABLE_MULTILIB`, `GCC_NO_EXECUTABLES`, `GLIBCXX_CONFIGURE`, `GLIBCXX_CHECK_GETTIMEOFDAY`, `GLIBCXX_ENABLE_LIBSTDCXX_TIME`, `GCC_TOPLEV_SUBDIRS`.
- Feature probes for headers and struct members: `AC_CHECK_HEADERS`, `AC_CHECK_MEMBER`, `AC_STRUCT_TIMEZONE`.
- Derived install variables: `slibdir`, `toolexecdir`, `toolexeclibdir`, `target_alias`, `version_specific_libs`.

## Control flow
Configuration starts by initializing the package and canonicalizing build/host/target triples. It then decides whether the build is native or cross, with a Darwin-specific exception that still permits native-like library/header reuse. After that, the file imports GCC/libstdc++ configuration helpers, probes time-related support, registers automake settings, and checks a large set of headers and struct members.

The second half computes install destinations. `--enable-version-specific-runtime-libs` and `--with-cross-host` alter `slibdir`, `toolexecdir`, and `toolexeclibdir`, which downstream makefiles consume for runtime installation. Finally it enables maintainer mode support and selects C/C++ compilers.

## Dependencies
- GCC top-level config macros and libtool macros from `../config` and the parent directory.
- The build compiler for `-print-multi-os-directory` and related multilib queries.
- System headers and libc features that become `HAVE_*` and `WE_HAVE_*` macros in `config.h`.

## Integration points
- `AC_CONFIG_HEADER(config.h)` feeds the `config.h` included by wrappers such as `KeyBoardLEDs.cc`, `ErrnoCategory.cc`, `wrapclock.cc`, `wrapsock.c`, `wraptime.cc`, `Break.c`, `libc.c`, and `CFileSysOp.cc`.
- The substituted variables are referenced directly by the listed `Makefile.am` and `Makefile.in` files.
- Struct-member probes such as `WE_HAVE_STRUCT_TM_*` and `WE_HAVE_STRUCT_TIMEVAL_*` are consumed in `wraptime.cc` and `wrapclock.cc`.

## Risks
- Cross-build behavior is complex; wrong native/cross classification changes installation directories and available probes.
- Time-related wrappers depend on many narrowly scoped feature macros. Missing or inconsistent probes can silently disable API surfaces by compiling stub paths.
- The file duplicates some `AC_CHECK_MEMBER` logic, which increases maintenance noise and raises the chance of inconsistent edits.

## Test/build signals
- Successful `autoreconf`/`configure` generation is the main signal that the macro set is coherent.
- A valid generated `config.h` should contain the expected `HAVE_*`, `_GLIBCXX_USE_*`, and `WE_HAVE_*` macros needed by the wrapper sources.
- Downstream build health is visible when the library makefiles can substitute `@slibdir@`, `@toolexeclibdir@`, `@target_alias@`, and similar variables without unresolved placeholders.
