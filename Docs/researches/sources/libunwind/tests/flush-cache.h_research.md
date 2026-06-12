# Research: sources/libunwind/tests/flush-cache.h

## Purpose
Declares a portable cache-flush interface for the dynamic-code tests.

## Important APIs/Data Structures
`flush_cache(ADDR, LEN)` as either `__builtin___clear_cache` or an extern function.

## Control Flow
If the compiler provides a built-in cache-clear primitive, the header maps `flush_cache` directly to it; otherwise it declares the assembly implementation from `flush-cache.S`.

## Dependencies
Uses `config.h` and optionally `<stddef.h>`.

## Integration Points
Included by `Gtest-dyn1.c` and `ia64-test-dyn1.c` in this subset.

## Risks
Choosing the wrong branch can leave dynamically generated code stale in instruction cache on architectures that require explicit maintenance.

## Test/Build Signals
Its build role is visible in the `_SOURCES` entries for `Gtest_dyn1`, `Ltest_dyn1`, and `ia64_test_dyn1` in `Makefile.am`.
