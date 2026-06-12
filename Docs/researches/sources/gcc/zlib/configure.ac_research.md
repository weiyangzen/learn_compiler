# Research: sources/gcc/zlib/configure.ac

## Purpose
This Autoconf input defines how GCC's vendored `zlib` subtree is configured when built standalone or as a GCC target library. It wires Automake, libtool, GCC-specific multilib handling, and install path selection into a generated `configure` script and `Makefile`.

## Important APIs/Data Structures
- Autoconf/Automake macros: `AC_INIT`, `AC_CONFIG_SRCDIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_PROG_LIBTOOL`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- GCC-specific macros: `AM_ENABLE_MULTILIB`, `GCC_NO_EXECUTABLES`, `GCC_CET_FLAGS`, `GCC_WITH_TOOLEXECLIBDIR`.
- User-visible configure switches: `--with-target-subdir`, `--with-cross-host`, `--enable-multilib`, `--with-system-zlib`, `--enable-host-shared`, `--enable-host-pie`.
- Substituted variables: `COMPPATH`, `CFLAGS`, `CET_FLAGS`, `toolexecdir`, `toolexeclibdir`, `PICFLAG`, `enable_host_shared`, `enable_host_pie`.

## Control Flow
Configuration starts by identifying the package and target context, then conditionally enables multilib support when running inside GCC subdirectories. It computes `COMPPATH`, parses cross and multilib options, suppresses executable tests for cross-tool builds, and redefines Autoconf's precious-variable handling so `CC` can be multilib-adjusted safely.

The script then discovers compiler and preprocessor tools, injects CET flags, and either hard-codes libc feature availability for cross builds or probes `mmap`, `memcpy`, and `strerror` on native builds. Finally, it calculates tool install directories, adjusts them with GCC's multi-OS suffix when available, derives `PICFLAG` from host shared/PIE options, and emits the final `Makefile`.

## Dependencies
- Requires Autoconf, Automake, and libtool.
- Assumes GCC build-system macro definitions are available.
- Depends on `zlib.h` existing to anchor `AC_CONFIG_SRCDIR`.
- Consumes compiler behavior such as `$CC -print-multi-os-directory`.

## Integration Points
- Feeds directly into GCC's top-level multilib and target-library build orchestration.
- Produces substitutions consumed by `sources/gcc/zlib/Makefile.in`.
- Aligns installation paths with GCC's `toolexec` conventions so target runtimes can find the built library.

## Risks
- The file mixes generic Autotools logic with GCC-private macros, so using it outside the GCC build environment can fail.
- Structure depends on cross-build assumptions like hard-coded `HAVE_MEMCPY`/`HAVE_STRERROR`, which can hide mismatches with unusual target runtimes.
- Install-path logic is sensitive to GCC driver behavior; incorrect `-print-multi-os-directory` output can misplace artifacts.

## Test/Build Signals
- Successful `autoconf` generation and `configure` execution are the primary signals.
- The presence of generated `Makefile` with substituted `PICFLAG`, `toolexecdir`, and `toolexeclibdir` values indicates the macro flow completed.
- Cross-build safety is signaled by `GCC_NO_EXECUTABLES` and the absence of runtime probe failures.
