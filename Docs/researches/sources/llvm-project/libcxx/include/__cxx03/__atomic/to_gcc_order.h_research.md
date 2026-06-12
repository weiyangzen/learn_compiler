# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/to_gcc_order.h

## Purpose
`to_gcc_order.h` converts libc++ `memory_order` values to GCC/Clang `__atomic` builtin order constants.

## Important APIs/Data Structures
It defines `__to_gcc_order(memory_order)` and `__to_gcc_failure_order(memory_order)` when the compiler exposes the required `__ATOMIC_*` constants.

## Control Flow
Both helpers use nested conditional expressions rather than a switch. The failure-order conversion downgrades release to relaxed and acq_rel to acquire as required for compare-exchange failure semantics.

## Dependencies
It depends on memory-order definitions, config macros, and compiler-provided `__ATOMIC_RELAXED` through `__ATOMIC_SEQ_CST` constants.

## Integration Points
The GCC-style branch of `cxx_atomic_impl.h` uses these helpers for all builtin atomic operations and compare-exchange failure orders.

## Risks
Incorrect mapping would silently change synchronization semantics. The helpers are only defined when all expected compiler constants exist, so backend selection must ensure availability.

## Test/Build Signals
Build signals include successful compilation of GCC-builtin atomic backend. Tests should validate each memory order maps to the expected builtin constant, especially compare-exchange failure downgrades.
