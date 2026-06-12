# Research: sources/linux/include/asm-generic/atomic.h

## Purpose
Provides a generic C implementation of 32-bit atomic counter operations for architectures that build atomics from `cmpxchg` or interrupt disabling.

## Important APIs/Data Structures
Macro templates generate `generic_atomic_add/sub/and/or/xor`, return variants, and fetch variants. The header maps `arch_atomic_*` operations and read/set to these generic helpers.

## Control Flow
On SMP, operations loop with `arch_cmpxchg()` until the observed counter matches and the update succeeds. On non-SMP, operations save local IRQ flags, update the counter directly, and restore IRQs.

## Dependencies
Includes `asm/cmpxchg.h`, `asm/barrier.h`, and on non-SMP `linux/irqflags.h`. Requires `atomic_t` and `READ_ONCE`/`WRITE_ONCE` availability from the broader atomic include path.

## Integration Points
Used by architecture ports that rely on asm-generic atomic operations while exposing the standard Linux `arch_atomic_*` interface.

## Risks
SMP correctness depends on a valid `arch_cmpxchg()`. Non-SMP correctness depends on interrupt disabling being sufficient. Memory-order semantics come from the surrounding atomic API and barriers.

## Test/Build Signals
Atomic selftests, lock/RCU stress, and architecture builds using generic atomics are key signals. Compile failures often indicate missing `cmpxchg` or atomic type definitions.
