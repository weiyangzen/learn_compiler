# Research: sources/llvm-project/libc/config/linux/x86_64/exclude.txt

## Purpose
Prunes x86_64 Linux entrypoints when platform features are unavailable.

## Important APIs/data structures
Uses `try_compile` to set `has_sys_random`, CMake `CheckSymbolExists` for `SYS_faccessat2`, and appends labels to `TARGET_LLVMLIBC_REMOVED_ENTRYPOINTS`.

## Control flow
First, a small compile check tests `sys/random.h` support; if absent, `libc.src.sys.stat.stat` is removed and `libc.src.sys.random.getrandom` is also removed for non-full builds. Then `SYS_faccessat2` is checked and `libc.src.unistd.faccessat` is removed if absent.

## Dependencies
Depends on CMake compile checks, `${LIBC_SOURCE_DIR}/cmake/modules/system_features/check_sys_random.cpp`, system headers, and the full-build flag.

## Integration points
Runs alongside x86_64 entrypoint selection to tailor the final Linux surface to build-host capabilities.

## Risks
Compile-time feature checks may not perfectly describe runtime availability. Removing `stat` based on `sys/random.h` is an inferred platform-age proxy and could be conservative.

## Test/build signals
Configure logs, final removed-entrypoint lists, and builds on older Linux environments validate the exclusion paths.
