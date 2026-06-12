# Research: sources/gcc/libssp/configure.ac

## Purpose
Defines the autoconf entry point for `libssp`. It probes compiler, linker, libc, and installation-layout capabilities so the generated `configure` script can decide which fortified wrappers, visibility features, symbol versioning mode, and install paths should be built.

## Important APIs/data structures
- Autoconf/automake macros such as `AC_INIT`, `AC_CONFIG_SRCDIR`, `AM_ENABLE_MULTILIB`, `AC_CHECK_HEADERS`, `AC_CHECK_FUNCS`, `AC_RUN_IFELSE`, `AM_PROG_LIBTOOL`, and `AC_CONFIG_FILES`.
- Configuration variables including `version_specific_libs`, `ssp_use_symver`, `ssp_have_usable_vsnprintf`, `toolexecdir`, `toolexeclibdir`, `XCFLAGS`, and `target_alias`.
- Feature defines emitted into `config.h`, notably `HAVE_HIDDEN_VISIBILITY`, `HAVE_USABLE_VSNPRINTF`, `HAVE_MEMMOVE`, `HAVE_MEMPCPY`, `HAVE_STRNCPY`, and `HAVE_STRNCAT`.

## Control flow
Initial setup identifies the source anchor (`ssp.c`), canonicalizes host/target, enables multilib handling, and forces `AC_PROG_CC` to use the multilib-adjusted compiler. The script then rejects non-GCC compilers, tests `-fstack-protector`, appends CET flags, probes hidden visibility and symbol versioning support, checks needed headers/functions/declarations, runs a behavioral `vsnprintf` test, computes tool-exec installation directories, derives the GCC version for version-specific layouts, and finally emits `Makefile` plus `ssp/ssp.h`.

## Dependencies
Relies on autoconf, automake, libtool, GCC-specific m4 helpers such as `GCC_CET_FLAGS`, `GCC_WITH_TOOLEXECLIBDIR`, and `GCC_BASE_VER`, and the ability to compile or link tiny probe programs. The runtime source files depend on the resulting `config.h` feature macros.

## Integration points
This file controls whether wrappers in files such as `memmove-chk.c`, `mempcpy-chk.c`, `strncpy-chk.c`, `snprintf-chk.c`, `sprintf-chk.c`, `vsnprintf-chk.c`, and `vsprintf-chk.c` are compiled behind feature guards. It also enables the hidden-visibility path used by `ssp.c` and `ssp-local.c`, and determines installation behavior for generated headers under `ssp/`.

## Risks
Many decisions are host-sensitive and depend on whether the build machine can execute probe binaries. The `gcc_no_link` fallback defines `HAVE_STRNCPY` and `HAVE_STRNCAT` optimistically, so cross or no-link builds can diverge from actual target libc behavior. Symbol-versioning detection also depends on linker-specific flags and may silently downgrade to no versioning.

## Test/build signals
Successful builds should produce `config.h`, `Makefile`, and `ssp/ssp.h` with feature macros matching the probed platform. The strongest behavioral signal is the `AC_RUN_IFELSE` check that validates `vsnprintf` truncation semantics; a failure here disables the formatted-output wrappers that depend on `HAVE_USABLE_VSNPRINTF`.
