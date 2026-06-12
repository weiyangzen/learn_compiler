# Research: sources/linux/arch/powerpc/mm/mmu_context.c

## Purpose
Implements the common `switch_mm_irqs_off()` logic for PowerPC and the non-Book3S64 `arch_exit_mmap()` cleanup path.

## Important APIs and Data Structures
- Main entry point is `switch_mm_irqs_off(struct mm_struct *prev, struct mm_struct *next, struct task_struct *tsk)`.
- Supporting helper `switch_mm_pgdir()` updates subarchitecture-specific current-PGD storage in the thread struct or PACA.
- `arch_exit_mmap()` frees per-MM PTE fragments on configurations that do not use the Book3S64 path.

## Control Flow
The switch path first checks whether the target MM is newly active on this CPU, and if so updates `mm_cpumask(next)`, increments `active_cpus`, and issues the full barrier documented by the radix/hash TLB flush comments. It then stores the PGD in the appropriate per-CPU/task location, short-circuits self-switches, stops Altivec streams if present, runs membarrier logic when reusing an MM on the same CPU, and finally delegates the hardware-specific context change to `switch_mmu_context()`.

## Dependencies
Depends on generic MM masks/counters, scheduler task state, PowerPC MMU context hooks, PACA access, Altivec feature bits, and PTE fragment allocation helpers.

## Integration Points
This file sits directly on the scheduler MM-switch path and coordinates with the radix/hash TLB invalidation ordering assumptions described in comments. The non-64S `arch_exit_mmap()` hook integrates with MM teardown.

## Risks
The barrier pairing with TLB invalidation code is a key correctness contract; changing this function without matching flush-side changes risks stale translations on other CPUs. The file also has configuration-specific per-task/PACA bookkeeping that must match the active MMU family.

## Test and Build Signals
No explicit init hooks; correctness is exercised on every task MM switch. Compile-time branches depend on `CONFIG_PPC32`, `CONFIG_PPC_BOOK3E_64`, `CONFIG_PPC_KUAP`, and `CONFIG_PPC_BOOK3S_64`.
