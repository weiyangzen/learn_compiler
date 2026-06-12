# Research: sources/gcc/libphobos/m4/druntime/libraries.m4

## Purpose
This macro file manages external library dependencies and related capability checks for druntime/Phobos: `dlopen`, networking libs, zlib, libatomic, libbacktrace, libc quirks, `swapcontext`, and Valgrind.

## Important APIs/data structures
- Macros: `DRUNTIME_LIBRARIES_DLOPEN`, `DRUNTIME_LIBRARIES_NET`, `DRUNTIME_LIBRARIES_ZLIB`, `DRUNTIME_LIBRARIES_ATOMIC`, `DRUNTIME_LIBRARIES_BACKTRACE`, `DRUNTIME_LIBRARIES_CLIB`, `DRUNTIME_LIBRARIES_UCONTEXT`, `DRUNTIME_LIBRARIES_VALGRIND`.
- Key substituted variables/booleans: `LIBZ`, `LIBATOMIC`, `LIBBACKTRACE`, `DCFG_HAVE_LIBATOMIC`, `BACKTRACE_SUPPORTED`, `BACKTRACE_USES_MALLOC`, `BACKTRACE_SUPPORTS_THREADS`, `DCFG_HAVE_QSORT_R`.

## Control flow
- Reuses libtool’s `dlopen` result, probes `socket`/`nsl` ordering when needed, and decides between system zlib and GCC’s bundled zlib.
- Maps `--without-libatomic` and `--without-libbacktrace` into convenience library dependencies or disabled states.
- Checks libc for `qsort_r`, tests whether `swapcontext` must be found when no asm fiber switcher exists, and validates Valgrind headers/macros when valgrind checking is requested.

## Dependencies
- Uses both C and D language probes depending on the library.
- Depends on sibling GCC trees (`../../zlib`, `../../libatomic`, `../../libbacktrace`) when bundled libraries are selected.
- Consumes libtool’s `lt_cv_dlopen_libs`.

## Integration points
- Feeds Makefile link dependencies for both druntime and Phobos.
- Controls generated config for runtime facilities like backtraces, atomics, GC valgrind annotations, and `swapcontext` fallback support.

## Risks
- Some probes are run-vs-link sensitive, notably zlib; cross builds are intentionally conservative and may disable system libraries even when present.
- The `swapcontext` decision has to stay in sync with druntime fiber version logic, as the comment warns.
- Bundled-library relative paths assume GCC source-tree layout.

## Test/build signals
- Strong build signals include whether `LIBZ`, `LIBATOMIC`, or `LIBBACKTRACE` point at convenience libraries or remain empty.
- Valgrind checking produces both `config.h` defines and hard configure failures if requested headers are missing.
