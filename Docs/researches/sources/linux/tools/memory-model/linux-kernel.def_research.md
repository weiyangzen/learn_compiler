# Research: sources/linux/tools/memory-model/linux-kernel.def

## Purpose
Defines C-like Linux kernel concurrency macros for LKMM/herd litmus tests, mapping kernel primitives to model events such as loads, stores, fences, locks, RCU, SRCU, exchanges, compare-exchanges, and atomic operations.

## Important APIs/Data Structures
Macro families include `READ_ONCE`, `WRITE_ONCE`, acquire/release helpers, `smp_*` fences, spinlock APIs, RCU/SRCU primitives, `xchg`/`cmpxchg` variants, and many `atomic_*` operation variants. Each maps to model primitives like `__load{ONCE}`, `__store{RELEASE}`, `__fence{MB}`, `__xchg{ACQUIRE}`, and `__atomic_op_return{MB}`.

## Control Flow
There is no runtime flow. The herd/LKMM parser expands these macro definitions while interpreting litmus tests before checking them against the memory model.

## Dependencies
Loaded by `linux-kernel.cfg`. Depends on the LKMM model language recognizing the internal primitives used in expansions.

## Integration Points
Litmus tests can be written using familiar kernel APIs instead of raw model primitives. This file is central to aligning test syntax with kernel concurrency semantics.

## Risks
A wrong macro expansion changes the modeled semantics of many tests. Coverage is broad for atomic int-style APIs but may lag newer kernel primitives. Names and tags must stay synchronized with `linux-kernel.cat`/bell expectations.

## Test/Build Signals
Signals are successful parsing of litmus tests using these macros and expected results from `checklitmus.sh`/`checkalllitmus.sh`.
