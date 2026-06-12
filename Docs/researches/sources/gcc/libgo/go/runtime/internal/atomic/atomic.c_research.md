# Research: sources/gcc/libgo/go/runtime/internal/atomic/atomic.c

## Purpose
This file implements libgo runtime-internal atomic primitives in C and exports them under Go symbol names. It gives the runtime a portable fallback layer for loads, stores, swaps, compare-and-swap, bitwise updates, and fetch-add operations using GCC `__atomic` builtins.

## Important APIs/Data Structures
- Exported runtime symbols via `__asm__ (GOSYM_PREFIX "...")`, including:
  - Loads: `Load`, `Loadp`, `Load8`, `Load64`, `LoadAcq`, `LoadAcq64`, `LoadAcquintptr`, `Loaduintptr`, `Loaduint`, `Loadint32`, `Loadint64`
  - Arithmetic/exchange: `Xadd`, `Xaddint32`, `Xadd64`, `Xadduintptr`, `Xaddint64`, `Xchg`, `Xchgint32`, `Xchg64`, `Xchgint64`, `Xchguintptr`
  - Bitwise: `And8`, `Or8`, `And`, `Or`
  - CAS/store: `Cas`, `Cas64`, `CasRel`, `Casint32`, `Casint64`, `Casp1`, `Casuintptr`, `Store`, `Store8`, `Storeint32`, `Store64`, `StoreRel`, `StoreRel64`, `Storeint64`, `StoreReluintptr`, `Storeuintptr`, `StorepNoWB`
- `panicUnaligned` is an external runtime entry used when 64-bit operations are attempted on misaligned addresses.
- No custom structs are defined; the API surface is entirely function-based.

## Control Flow
Each exported function is a thin wrapper:
1. Optionally checks 64-bit alignment with `((uintptr_t)ptr & 7) != 0`.
2. Calls `panicUnaligned()` on failing alignment checks for operations that require 8-byte alignment.
3. Delegates to a single GCC builtin such as `__atomic_load_n`, `__atomic_store_n`, `__atomic_add_fetch`, `__atomic_exchange_n`, `__atomic_compare_exchange_n`, `__atomic_and_fetch`, or `__atomic_or_fetch`.

Ordering is encoded per function. Most operations are sequentially consistent, while `LoadAcq`, `LoadAcq64`, `LoadAcquintptr`, `CasRel`, `StoreRel`, `StoreRel64`, and `StoreReluintptr` use acquire or release semantics for runtime synchronization protocols.

## Dependencies
- `stdint.h` for fixed-width integer types.
- `runtime.h` for Go runtime types like `uintgo`, `intgo`, `uintptr_t` aliases, and `GOSYM_PREFIX`.
- GCC/compatible support for `__atomic_*` builtins and the `no_split_stack` attribute.

## Integration Points
- This is a runtime-private layer, exported into Go’s symbol namespace as `runtime/internal/atomic`.
- Higher-level runtime code can call these functions from Go without architecture-specific assembly for every operation.
- `StorepNoWB` is an integration point with the GC/write-barrier model because it stores pointers explicitly "NoWB", meaning callers are responsible for only using it when bypassing the write barrier is valid.

## Risks
- Misaligned 64-bit access is handled by panicking, so callers must obey alignment contracts exactly.
- The file assumes compiler support for GCC `__atomic` builtins and may behave differently on weaker toolchains.
- `Storeint64` and `Casint64` do not perform the same explicit alignment check pattern as all other 64-bit integer variants, so correctness depends on platform guarantees and caller discipline.
- Because these functions are runtime primitives, any semantic mismatch in memory ordering can surface as rare scheduler, GC, or synchronization bugs.

## Test/Build Signals
- Use of `no_split_stack` indicates these functions run in stack-sensitive runtime contexts.
- The symbol names map directly into runtime package APIs, showing this file is build-critical rather than optional test code.
- The presence of acquire/release variants and pointer-specific routines signals that runtime synchronization semantics, not only user-facing atomics, depend on this implementation.
