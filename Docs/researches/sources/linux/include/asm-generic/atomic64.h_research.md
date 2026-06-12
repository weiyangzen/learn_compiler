# Research: sources/linux/include/asm-generic/atomic64.h

## Purpose
Declares generic 64-bit atomic operations for architectures without native 64-bit atomic instruction support, typically implemented with locks elsewhere.

## Important APIs/Data Structures
Defines `atomic64_t` as an aligned `s64` counter and `ATOMIC64_INIT`. Declares generic read/set, add/sub, and/or/xor, return/fetch variants, `dec_if_positive`, `cmpxchg`, `xchg`, and `fetch_add_unless`, then maps `arch_atomic64_*` names to those implementations.

## Control Flow
No implementation flow is in the header; it declares out-of-line helpers and maps architecture API names to them.

## Dependencies
Includes `linux/types.h` for `s64` and alignment support. Requires the generic atomic64 implementation object to be linked when used.

## Integration Points
Used by 32-bit or simple architectures that need the standard Linux 64-bit atomic API without native instructions.

## Risks
The backing implementation must provide correct locking and memory-order semantics. Alignment is important to avoid torn 64-bit accesses on weaker targets.

## Test/Build Signals
Build/link success verifies implementation availability. Atomic64 selftests and stress tests validate correctness under concurrency.
