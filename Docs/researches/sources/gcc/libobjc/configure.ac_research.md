# Research: sources/gcc/libobjc/configure.ac

## Purpose
`configure.ac` defines the autoconf logic for building `libobjc`, selecting install paths, host-specific linker flags, multilib handling, TLS support checks, and optional Boehm GC integration. It is the build-time contract that decides which runtime variants and compiler flags the rest of the listed sources are compiled with.

## Important APIs/Data Structures
Autoconf and GCC helper macros dominate the file: `AC_INIT`, `AC_CONFIG_HEADERS`, `AM_ENABLE_MULTILIB`, `GCC_WITH_TOOLEXECLIBDIR`, `GCC_CET_FLAGS`, `GCC_CHECK_TLS`, and `AC_CONFIG_FILES([Makefile])`. Key configuration variables include `VERSION`, `toolexecdir`, `toolexeclibdir`, `includedirname`, `libsuffix`, `extra_ldflags_libobjc`, and the GC-related `OBJC_GCFLAGS`, `OBJC_BOEHM_GC`, `OBJC_BOEHM_GC_INCLUDES`, and `OBJC_BOEHM_GC_LIBS`.

## Control Flow
The script first establishes package identity and canonical host/target information, then computes installation directories with special handling for version-specific runtime libs, cross builds, and Darwin naming. It next probes tools, compiler properties, headers, TLS, and target flags before entering the optional Boehm-GC detection path, which can use explicit include/lib directories or probe the system installation. It finishes by substituting the derived variables into `Makefile` generation.

## Dependencies
This file depends on autoconf, automake, libtool, GCC top-level macros, and target compiler probes such as `--print-multi-os-directory` and `--print-multi-directory`. The GC path depends on `<gc/gc.h>` and a linkable `libgc` or `libgc.la` when `--enable-objc-gc` is active.

## Integration Points
The generated `config.h` controls conditional compilation in runtime sources such as `gc.c`, `memory.c`, and `objc-sync.c` through macros like `OBJC_WITH_GC` and `HAVE_TLS`. The selected install names and suffixes also govern the public headers under `sources/gcc/libobjc/objc/` and the produced runtime libraries (`libobjc` and optional `libobjc_gc`).

## Risks
The highest-risk paths are multilib resolution and GC discovery: mismatched `--with-target-bdw-gc-*` settings, wrong multilib tuple selection, or a link-only probe that passes on one configuration but fails at runtime on another target. Darwin and Windows linker flag branches are also fragile because they encode platform-specific behavior in shell conditionals rather than compile-time tests.

## Test/Build Signals
Successful configuration produces `Makefile` and `config.h` with coherent `OBJC_GCFLAGS`/`OBJC_BOEHM_GC*` substitutions and no header or toolchain sanity errors. Failing signals include the explicit `AC_MSG_ERROR` branches for missing `stdio.h`, malformed GC path options, or a required but unavailable system Boehm GC installation.
