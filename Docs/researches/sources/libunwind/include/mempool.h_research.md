# Research: sources/libunwind/include/mempool.h

## Purpose
This header defines libunwind’s fixed-size memory-pool abstraction. The pool exists so unwinding can continue in low-memory or allocator-lock-sensitive situations where ordinary `malloc` would be unsafe.

## Important APIs/Data Structures
- Dispatch macros: `sos_alloc`, `mempool_init`, `mempool_alloc`, `mempool_free`.
- Opaque-ish structure `struct mempool` with lock, object sizing, reserve accounting, and a freelist.
- Functions: `sos_alloc`, `mempool_init`, `mempool_alloc`, `mempool_free`.

## Control Flow
- Pools are initialized with an object size and reserve target.
- Allocation first prefers freelist-managed storage; implementation comments indicate replenishment happens through `mmap`-style mechanisms rather than the normal allocator.
- `sos_alloc` provides one-way emergency allocation for objects that do not fit the pool model.

## Dependencies
- Includes `libunwind_i.h`, inheriting pthread and low-level OS dependencies.
- Runtime behavior depends on the internal implementation in `src/mi/mempool.c`.

## Integration Points
- Used by DWARF state caches (`dwarf_reg_state_pool`, `dwarf_cie_info_pool`) and likely other internal hot paths that must remain unwind-safe.

## Risks
- Fixed-size pools trade flexibility for safety; underestimate reserve sizing and unwinding can still fail under pressure.
- Locking strategy must remain signal/concurrency aware because one design goal is allocator-lock independence.

## Test/Build Signals
- Signals are indirect through robust unwinding under memory pressure and multithreaded scenarios.
- Compile-time integration is visible because many internal headers reference the pool type and macros.
