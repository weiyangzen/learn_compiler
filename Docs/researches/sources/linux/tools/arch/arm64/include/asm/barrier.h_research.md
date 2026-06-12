# Research: sources/linux/tools/arch/arm64/include/asm/barrier.h

## Purpose
This tools header provides AArch64 memory barrier and acquire/release primitives compatible with kernel-style synchronization code used in tools.

## Important APIs/Data Structures
It defines `mb`, `wmb`, and `rmb` using `dmb ish`, `dmb ishst`, and `dmb ishld`. It defines SMP variants with the same instructions. `smp_store_release` and `smp_load_acquire` use inline assembly with type-size-specific stores/loads and release/acquire ordering.

## Control Flow
Barrier macros expand directly into inline assembly. Acquire/release helpers select instruction forms based on operand size and emit ordered memory accesses.

## Dependencies
It depends on AArch64 assembly syntax and compiler support for inline asm constraints. It is intended for tools compiled for arm64.

## Integration Points
Shared userspace tooling that mirrors kernel synchronization APIs can include this architecture header for arm64 builds.

## Risks
Operand-size handling in acquire/release macros must match supported scalar sizes; unsupported sizes can fail compilation or produce wrong ordering. Using these macros outside arm64 is invalid.

## Test/Build Signals
Arm64 tools builds using lock-free structures or ring buffers should compile and produce expected `dmb`, load-acquire, and store-release instructions.
