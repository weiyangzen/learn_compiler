# Research: sources/linux/arch/powerpc/lib/locks.c

## Purpose
This file implements SPLPAR-specific lock-yield helpers for older PowerPC SMP spinlock and rwlock paths on shared processors.

## Important APIs/Data Structures
The main functions are `splpar_spin_yield()` and `splpar_rw_yield()`. The important data elements are `arch_spinlock_t::slock`, `arch_rwlock_t::lock`, the holder CPU encoded in the low 16 bits, and the hypervisor-facing `yield_count_of()` / `yield_to_preempted()` contract.

## Control Flow
Both helpers read the lock word, decode the apparent owner CPU, and reject the fast path if the lock is free or no writer is present. They then read the owner's yield count to determine whether the virtual CPU is preempted. After an `rmb()`, they re-check the lock value for stability and call `yield_to_preempted()` only if the same owner still appears to hold the lock.

## Dependencies
The code is compiled only under `CONFIG_PPC_SPLPAR` and depends on hypervisor call support from `asm/hvcall.h` and SMP helpers from `asm/smp.h`.

## Integration Points
This object is used only when queued spinlocks are not selected; the makefile includes it in the 64-bit SMP library as the fallback lock-yield implementation.

## Risks
The helpers infer ownership from a compact lock encoding, so stale observations are possible. The memory barrier and value re-check are the main defense against yielding based on outdated state.

## Test/Build Signals
The makefile selects `locks.o` only when `CONFIG_SMP` is enabled and `CONFIG_PPC_QUEUED_SPINLOCKS` is not. There are no local tests; the code is effectively a compatibility path.
