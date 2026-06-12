# Research: sources/gcc/libsanitizer/configure.ac

## Purpose
`configure.ac` is the top-level Autoconf definition for `libsanitizer`. It decides whether sanitizer subdirectories such as `hwasan/` are configured at all, computes install paths, probes platform/compiler capabilities, and substitutes link flags and feature macros into generated build files.

## Important APIs/Data Structures
Autoconf macros are the main API surface: `AC_ARG_ENABLE`, `AC_CHECK_LIB`, `AC_CHECK_FUNC`, `AC_CACHE_CHECK`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, and `AC_SUBST`. Important substituted values for HWASan are `HWASAN_SUPPORTED`, `link_libhwasan`, `toolexeclibdir`, and warning/config feature defines such as `HAVE_SYNC_FUNCTIONS` and `HAVE_ATOMIC_FUNCTIONS`.

## Control Flow
The script starts by initializing Automake/libtool, computing version-specific install directories, and loading target support from `configure.tgt`. It then probes common libraries (`-lpthread`, `-lm`, optional `-lrt`, `-ldl`), validates required Linux syscall/platform support, checks compiler atomic builtins, and finally emits `Makefile`s. HWASan-specific generation is gated by `if test "x$HWASAN_SUPPORTED" = "xyes"; then ... AC_CONFIG_FILES(... [hwasan], ...)`.

## Dependencies
It depends on Autoconf/Automake/libtool, GCC helper macros such as `GCC_WITH_TOOLEXECLIBDIR`, `GCC_BASE_VER`, and `ACX_PROG_CC_WARNING_OPTS`, plus `configure.tgt` for per-target sanitizer enablement.

## Integration Points
This file feeds `hwasan/Makefile.in`, `config.h`, and shared sanitizer link variables. The `link_libhwasan` substitution is consumed directly by the HWASan makefiles, and `HWASAN_SUPPORTED` decides whether the HWASan subdirectory participates in the build at all.

## Risks
Most failure modes are configuration-time, not runtime: unsupported kernels, missing atomic builtins, or wrong install path logic can silently disable HWASan or generate unusable makefiles. The platform checks are conservative, so stale target logic in `configure.tgt` can prevent valid builds.

## Test/Build Signals
Signals are explicit in the file: `AM_CONDITIONAL(HWASAN_SUPPORTED, ...)`, `AC_CONFIG_FILES(... [hwasan], ...)`, link-library probes for `link_libhwasan`, and warning policy setup through `WARN_FLAGS`. Successful configuration should generate `hwasan/Makefile` and define expected feature macros in `config.h`.
