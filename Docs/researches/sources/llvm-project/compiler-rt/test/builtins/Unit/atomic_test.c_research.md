# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/atomic_test.c

## Purpose
This is a single-threaded sanity test for compiler-rt's library implementations of C atomic support functions. It verifies generic sized operations and specialized 1, 2, 4, 8, and conditionally 16 byte entry points.

## Important APIs/Data Structures
The file declares `__atomic_is_lock_free`, generic `__atomic_load/store/exchange/compare_exchange` using asm labels, and many fixed-width `__atomic_*_{1,2,4,8,16}` functions. Global fixtures include aligned `data[32]`, scalar globals `a8` through `a64`, optional `a128`, matching `b*` variables, and macros for narrowing expected values.

## Control Flow
`main()` runs helper groups for loads, stores, exchanges, compare-exchanges, fetch operations, and lock-free queries. Each helper iterates memory-order constants and verifies both aligned and unaligned generic byte copies, then checks typed variants. `test_fetch_op()` covers add, sub, and, or, xor, nand, plus wraparound behavior. Failures call `abort()`.

## Dependencies
The test uses standard headers for bools, fixed-width integers, memory comparison, assertions, and process abort. It depends on compiler predefined atomics memory-order constants, `__USER_LABEL_PREFIX__`, and optional `__SIZEOF_INT128__`.

## Integration Points
Lit requires `librt_has_atomic` and links against `%librt`. Direct declarations intentionally bypass C atomic builtins so the runtime functions themselves are tested.

## Risks
The comment explicitly says the test is single-threaded, so it cannot prove inter-thread ordering or race correctness. Lock-free expectations are architecture-dependent and conservative. 16-byte testing follows the same condition as compiler-rt's `atomic.c`, which may not match all target ABI realities.

## Test/Build Signals
The test exits normally on success. Any unexpected value, memory copy result, or lock-free answer aborts the process, which lit treats as failure.
