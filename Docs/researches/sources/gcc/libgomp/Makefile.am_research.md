# Research: sources/gcc/libgomp/Makefile.am

## Purpose
This Automake source file defines how libgomp is built, linked, installed, documented, and tested. It is the primary high-level build description for the OpenMP/OpenACC runtime library within GCC.

## Important APIs/data structures
- Build structure: `SUBDIRS = testsuite`, `toolexeclib_LTLIBRARIES = libgomp.la`.
- Search/include path setup: `gcc_version`, `config_path`, `search_path`, `AM_CPPFLAGS`.
- Shared-library versioning logic: `libgomp.ver`, `libgomp_version_script`, `libgomp_la_LDFLAGS`, `libgomp_version_dep`.
- Source inventory: `libgomp_la_SOURCES` plus plugin `Makefrag.am` inclusion and optional `openacc.f90`.
- Installed headers: `omp.h`, `openacc.h`, `acc_prof.h`, Fortran module headers.
- Documentation generation: `TEXINFO_TEX`, `MAKEINFOFLAGS`, `info_TEXINFOS`, `stamp-geninsrc`, `stamp-build-info`.

## Control flow
At make time the file computes the GCC version, builds search/include paths, and defines how to compile and link `libgomp.la`. If versioned shared libraries are enabled, it preprocesses `libgomp.map` into `libgomp.ver` and selects GNU or Sun linker-script handling. It includes plugin build fragments, conditionally adds Fortran sources/modules, and provides rules for generated documentation and generated-in-source-tree info files.

## Dependencies
- Automake/libtool infrastructure.
- Configure substitutions such as `@get_gcc_base_ver@`, `LIBGOMP_BUILD_VERSIONED_SHLIB*`, `ENABLE_DARWIN_AT_RPATH`, and multilib support.
- Plugin make fragment `plugin/Makefrag.am`.
- Texinfo and optional Fortran compiler support.

## Integration points
- Generates `libgomp/Makefile.in`.
- Drives installation of runtime libraries and public OpenMP/OpenACC headers.
- Uses configuration decisions produced partly by macros in `acinclude.m4`.

## Risks
- Library version-script logic is linker-specific and easy to break on non-GNU or non-Solaris linkers.
- Source list and installed-header lists are ABI-sensitive for downstream toolchain consumers.
- Generated-in-source documentation targets can create source/build tree drift if used carelessly.

## Test/build signals
- Conditional versioned-shlib sections show the build is designed to adapt to linker capabilities.
- Inclusion of `testsuite` and documentation rules indicates this file owns both runtime and release artifacts, not just compilation.
