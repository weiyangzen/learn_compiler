# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/atomic_helpers.h

## Purpose
This header provides Scudo's small atomic wrapper layer over compiler `__atomic` builtins.

## Important APIs/Data Structures
It defines a `memory_order` enum aligned with `__ATOMIC_*` constants and atomic wrapper structs `atomic_u8`, `atomic_u16`, `atomic_s32`, `atomic_u32`, `atomic_u64`, and `atomic_uptr`. Functions include `atomic_load`, `atomic_store`, `atomic_thread_fence`, fetch add/sub/and/or, `atomic_exchange`, `atomic_compare_exchange_strong`, and relaxed convenience wrappers.

## Control Flow
Each operation checks alignment with `DCHECK`, then forwards to the matching `__atomic` builtin. `atomic_u64` is explicitly 8-byte aligned to support 32-bit platforms.

## Dependencies
It depends on Scudo `internal_defs.h` for types and assertions and on compiler support for GNU/Clang atomic builtins.

## Integration Points
Scudo chunk headers, allocator state, counters, and synchronization code use these wrappers instead of C++ standard atomics to avoid standard-library dependencies.

## Risks
The compare-exchange overload returning the observed value discards the boolean result intentionally; callers must understand that API. Alignment assumptions are critical for correctness.

## Test/Build Signals
Compilation and allocator concurrency tests signal that the atomic wrapper types match platform builtin requirements and memory-order constants.
