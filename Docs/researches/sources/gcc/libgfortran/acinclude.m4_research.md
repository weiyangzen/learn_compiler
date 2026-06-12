# Research: sources/gcc/libgfortran/acinclude.m4

## Purpose
`acinclude.m4` is the hand-maintained Autoconf macro library for `libgfortran`. It collects `m4_include` imports from the GCC top-level config helpers and defines the libgfortran-specific feature checks that later expand into `configure`. Its job is to discover compiler, linker, libc, filesystem, math-library, and instruction-set capabilities that affect runtime-library portability.

## Important APIs/data structures
- Autoconf macros such as `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, `AC_RUN_IFELSE`, `AC_COMPILE_IFELSE`, and `AC_DEFINE`.
- Exported local macros including `LIBGFOR_WORKING_GFORTRAN`, `LIBGFOR_CHECK_ATTRIBUTE_ALIAS`, `LIBGFOR_CHECK_ATOMIC_FETCH_ADD`, `LIBGFOR_CHECK_FLOAT128`, `LIBGFOR_CHECK_STRERROR_R`, and the AVX/FMA probes.
- Substituted build variables such as `LIBQUADSPEC`, `LIBQUADLIB`, `LIBQUADLIB_DEP`, `LIBQUADINCLUDE`, and `USE_IEC_60559`.

## Control flow
The file is declarative: macros are defined once, then invoked from `configure.ac`. Most checks follow a common pattern: cache a probe result, attempt compile/link/run tests, and emit `AC_DEFINE` or `AC_SUBST` when the target supports a feature. The large `_Float128` macro additionally derives linker flags for `libquadmath` and determines whether libc IEEE-128 entry points can replace that dependency.

## Dependencies
- GCC-wide config snippets from `../config/*.m4`.
- Autoconf/Automake/Libtool macro semantics.
- Host compiler support for x86 feature flags, `_Float128`, weak references, and runtime probe execution.

## Integration points
Generated `configure` logic consumes these macros to set preprocessor symbols later used by headers such as `c99_protos.h` and by optimized runtime code paths inside libgfortran.

## Risks
- `AC_RUN_IFELSE` results are guessed during cross-compilation, so Windows and similar targets rely on fallback heuristics.
- The `_Float128` branch is complex and tightly coupled to GCC driver/linker behavior.
- Generated constants like `HAVE_AVX512F` only prove compile support, not safe runtime dispatch.

## Test/build signals
- Strong build signal: many probes intentionally compile or link small programs, so stale compiler flags surface early during `configure`.
- Runtime-sensitive probes include unlink/stat/CRLF behavior checks.
- Failures here usually appear as misconfigured `config.h`, missing math entry points, or incorrect optional dependency linkage.
