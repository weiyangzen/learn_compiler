# Research: sources/gcc/libitm/Makefile.am

## Purpose
Defines the high-level automake description for building the GNU Transactional Memory runtime library `libitm`, its installed headers/spec file, generated documentation, and the nested testsuite directory.

## Important APIs/Data Structures
This file exposes build-system interfaces rather than runtime APIs. Important variables and targets include `SUBDIRS`, `AM_CPPFLAGS`, `AM_CXXFLAGS`, `toolexeclib_LTLIBRARIES`, `libitm_la_SOURCES`, `libitm_la_LDFLAGS`, version-script variables, `info_TEXINFOS`, `all-local`, `stamp-geninsrc`, and `stamp-build-info`.

## Control Flow
Automake expands this file into `Makefile.in`. The source list unconditionally includes `aatree.cc` plus other runtime sources, and conditionally appends architecture-specific files like `hwcap.cc`, `x86_sse.cc`, `x86_avx.cc`, and `futex.cc`. Link flags are adjusted for versioned shared libraries and Darwin rpaths. Documentation generation is split into conditional stamp targets for copying generated info files back into the source tree and for running `makeinfo`.

## Dependencies
Depends on configure substitutions such as `@config_path@`, `@get_gcc_base_ver@`, `$(libtool_VERSION)`, `LIBITM_BUILD_VERSIONED_SHLIB_*` conditionals, `ENABLE_DARWIN_AT_RPATH`, `GENINSRC`, and `BUILD_INFO`. It also includes `../multilib.am`.

## Integration Points
This make fragment is the build-level integration point tying `aatree.cc`/`aatree.h` into the full transactional memory runtime. It also defines the route by which the testsuite subdirectory is entered and how the installed `libitm.spec` header artifact is produced.

## Risks
Because this is the canonical automake source, edits here ripple into the generated `Makefile.in` and ultimately packaging/install behavior. Conditional source inclusion and linker script logic are platform-sensitive, so changes can easily break specific architectures without obvious local failures.

## Test/Build Signals
Strong build signal: the file explicitly lists `aatree.cc` in `libitm_la_SOURCES`, routes into `testsuite`, and contains the documentation and cleanup targets that govern normal maintainer workflows.
