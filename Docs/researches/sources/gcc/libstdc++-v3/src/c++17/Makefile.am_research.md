# Research: sources/gcc/libstdc++-v3/src/c++17/Makefile.am

## Purpose
Defines the Automake source list and compilation rules for the libstdc++ C++17 runtime sources. It determines which C++17 implementation files are built, which ones are conditional on dual ABI or extern-template support, and which compiler/link flags are used for the convenience library.

## Important APIs/Data Structures
- `noinst_LTLIBRARIES = libc++17convenience.la`: declares the hosted-only convenience archive for these sources.
- Source group variables:
  - `extra_string_inst_sources`
  - `extra_fs_sources`
  - `inst_sources`
  - `sources`
- Conditional blocks:
  - `ENABLE_DUAL_ABI` adds `cow-string-inst.cc` and `cow-fs_*.cc`.
  - `ENABLE_EXTERN_TEMPLATE` adds `ostream-inst.cc`, `string-inst.cc`, and possibly COW string instantiations.
  - `GLIBCXX_HOSTED` decides whether the convenience library is populated at all.
- Custom rules for `GLIBCXX_LDBL_ALT128_COMPAT` rebuild `floating_from_chars` and `floating_to_chars` with `-mabi=ibmlongdouble`.
- `AM_CXXFLAGS`, `LTCXXCOMPILE`, and `CXXLINK` override default automake/libtool behavior for this subdirectory.

## Control Flow
- Automake processes this file to produce `Makefile.in`.
- During configuration/build:
  - feature macros choose source-set expansions,
  - `vpath` resolves shared implementation files under `$(top_srcdir)/src/c++17`,
  - hosted builds populate `libc__17convenience_la_SOURCES`,
  - dual-ABI builds add dependency rules so `cow-*` objects rebuild when their shared implementation sources change,
  - alt-128 compatibility builds compile selected floating conversion sources with extra ABI flags.
- The custom libtool command variables ensure libstdc++ uses the intended compiler/link driver ordering and disable redundant shared/static duplicate compiles.

## Dependencies
- Includes `$(top_srcdir)/fragment.am`.
- Depends on Automake/libtool variables supplied by the higher-level libstdc++ configure process.
- References C++17 implementation sources such as `floating_from_chars.cc`, filesystem sources, `memory_resource.cc`, and dual-ABI wrappers.

## Integration Points
- This file is the authoritative source manifest for the `src/c++17` subdirectory.
- It integrates C++17 runtime pieces with global libstdc++ configuration knobs such as hosted/freestanding mode, dual ABI, and long-double ABI compatibility.
- The resulting convenience library is linked into the larger libstdc++ build rather than installed directly.

## Risks
- The conditional source logic is easy to break: omitting a dual-ABI or extern-template file changes symbol coverage and can cause link failures elsewhere.
- The custom libtool/compiler ordering is deliberate; simplifying it risks accidental `-lstdc++` self-dependency during library construction.
- The special `-mabi=ibmlongdouble` rules are architecture-sensitive and could silently diverge from the source-level expectations in `floating_from_chars.cc`.

## Test/Build Signals
- Successful `automake` regeneration and subsequent compilation of `libc++17convenience.la` are the immediate signals.
- Build variants matter: hosted vs freestanding, dual ABI on/off, extern templates on/off, and `GLIBCXX_LDBL_ALT128_COMPAT` each change the effective object set.
- Filesystem, memory resource, and `from_chars` tests rely indirectly on the sources selected here being present in the archive.
