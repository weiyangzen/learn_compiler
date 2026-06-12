# Research: sources/linux/arch/powerpc/lib/hweight_64.S

## Purpose
This file implements 64-bit PowerPC population-count helpers (`hweight`) with runtime selection between software fallbacks and hardware POPCNT instructions.

## Important APIs/Data Structures
The exported APIs are `__arch_hweight8`, `__arch_hweight16`, `__arch_hweight32`, and `__arch_hweight64`. The key structural mechanism is nested feature-fixup sections that choose between branches to `__sw_hweight*` routines and inline `PPC_POPCNTB`, `PPC_POPCNTW`, or `PPC_POPCNTD` sequences.

## Control Flow
Each entry point begins with a feature-fixup block. On CPUs without the relevant popcount feature, execution is patched to branch directly to the software implementation. On capable CPUs, the function runs the shortest available instruction sequence: byte popcount plus reduction for broad compatibility, or word/doubleword popcount on CPUs advertising `CPU_FTR_POPCNTD`. Each path masks the final result down to one byte before returning.

## Dependencies
It depends on `asm/feature-fixups.h`, PowerPC popcount opcodes, and external software helpers such as `__sw_hweight64`.

## Integration Points
These routines provide the architecture backend for generic bit-count helpers on PPC64, with runtime patching handled by the feature-fixup framework.

## Risks
The file relies on runtime text patching and notes that it depends on `-mminimal-toc`. If fixups are wrong, the kernel could branch to unavailable instructions on older CPUs.

## Test/Build Signals
The object is included in `obj64-y`, exports all four symbols, and is directly tied to the same feature-fixup machinery validated by the architecture selftests.
