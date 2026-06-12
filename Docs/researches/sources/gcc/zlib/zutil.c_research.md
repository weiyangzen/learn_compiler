# Research: sources/gcc/zlib/zutil.c

## Purpose
`zutil.c` provides small cross-platform utility implementations that support the rest of zlib: version reporting, compile-flag reporting, error-string lookup, fallback memory operations, and default allocation/free routines for platforms that do not supply custom hooks.

## Important APIs/Data Structures
`z_errmsg[10]` maps zlib status codes to static diagnostic strings and backs both `ERR_MSG` in `zutil.h` and the exported `zError(int)`.
`zlibVersion()` returns the public `ZLIB_VERSION` string from `zlib.h`.
`zlibCompileFlags()` encodes type sizes and compile-time feature macros into a packed `uLong` bitset.
`zmemcpy`, `zmemcmp`, and `zmemzero` are local fallback implementations compiled only when `HAVE_MEMCPY` is unavailable.
`zcalloc` and `zcfree` provide default allocator hooks, with multiple implementations selected by `SYS16BIT`, `__TURBOC__`, `M_I86`, and `STDC` feature tests.

## Control Flow
The file is mostly compile-time selected branches rather than runtime branching. At runtime, `zlibCompileFlags()` accumulates feature bits through a sequence of `switch` and `#ifdef` checks. The allocation path dispatches by build target: Turbo C normalizes far pointers and records them in a small global table, Microsoft 16-bit mode uses `_halloc`/`_hfree`, and normal hosted targets fall back to `malloc` or `calloc`. In debug builds, `z_error()` prints a fatal message and exits.

## Dependencies
The implementation includes `zutil.h` for internal macros and type aliases and includes `gzguts.h` when `Z_SOLO` is not defined. It relies on platform C runtime allocation routines, optional DOS-specific far-memory APIs, and standard `fprintf`, `exit`, and `free`.

## Integration Points
The exported helpers back public declarations from `zlib.h`, especially `zlibVersion`, `zlibCompileFlags`, and `zError`.
Other zlib compilation units use `zcalloc` and `zcfree` when callers leave `zalloc` and `zfree` as `Z_NULL`.
`ERR_MSG` in `zutil.h` indexes `z_errmsg`, so error propagation across the library depends on this table staying aligned with the numeric error range.

## Risks
The 16-bit allocation branches use global mutable state (`next_ptr`, `table`) and explicitly note lack of concurrency protection.
`zlibCompileFlags()` is a bit-packed compatibility surface; adding or reordering bits would silently break tooling that interprets the result.
The fallback `malloc(items * size)` path does not guard against multiplication overflow, so correctness depends on upstream bounds.

## Test/Build Signals
The source is heavily conditioned by compile-time macros, so successful coverage requires building on representative configurations rather than a single host.
The presence of debug-only `z_error()` and optional fallback memory routines signals that portability testing, not just algorithm testing, matters here.
`zlibVersion()` and `zlibCompileFlags()` are observable, low-level smoke-test entry points for confirming that the library and headers match the intended build.
