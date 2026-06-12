# Research: sources/linux/arch/arm64/include/asm/percpu.h

## Purpose
Implements the arm64 low-level per-CPU access machinery, including CPU-offset register handling and atomic local updates that dispatch between LL/SC and LSE backends.

## Important APIs/Data Structures
Important interfaces are `set_my_cpu_offset()`, `__hyp_my_cpu_offset()`, `__kern_my_cpu_offset()`, `__my_cpu_offset`, generated helpers like `__percpu_read_*`, `__percpu_write_*`, `__percpu_add_case_*`, `__percpu_add_return_case_*`, and the public `this_cpu_*` macros for read/write/add/or/and/xchg/cmpxchg operations.

## Control Flow
The header first defines how the current CPU’s percpu base is stored and read from `TPIDR_EL1` or `TPIDR_EL2` depending on VHE/nVHE context. It then generates size-specialized atomic update routines that embed either LL/SC sequences or LSE atomics via alternatives patching. Finally it wraps all public `this_cpu_*` operations in preemption-disable regions so raw CPU-local pointers remain stable in preemptible kernels.

## Dependencies
Depends on preemption helpers, alternatives, cmpxchg, stack-pointer hazards, sysregs, and the LSE atomic dispatch macros from `lse.h`.

## Integration Points
This is the core arm64 percpu primitive layer used throughout the kernel. Scheduler, interrupts, statistics, and KVM hyp code all rely on its current-CPU offset and atomic local-update behavior.

## Risks
Per-CPU access bugs are pervasive and hard to diagnose. Wrong TPIDR selection, missing hazards, or mismatched atomic semantics between LL/SC and LSE paths can corrupt CPU-local state under contention or migration.

## Test/Build Signals
Signals are successful SMP boots, correct percpu accounting under stress, and concurrency tests passing on both LSE and non-LSE hardware.
