# Research: sources/linux/arch/arm/kernel/sleep.S

## Purpose
This file provides the low-level assembly suspend/resume paths for ARM CPUs, including per-CPU suspend-state allocation, MPIDR-hash indexing, MMU re-enable sequencing, and resume entry code.

## Important APIs/data structures
- `__cpu_suspend`: entry that saves caller context and invokes the suspend finisher.
- `cpu_suspend_abort`: restore path when the finisher returns nonzero.
- `cpu_resume_mmu`: identity-mapped MMU re-enable stub.
- `cpu_resume`, `cpu_resume_arm`, `cpu_resume_no_hyp`: resume entries for different configurations.
- Data object `sleep_save_sp`: stash for per-CPU physical pointers to saved suspend contexts.
- Macro `compute_mpidr_hash`: reconstructs the logical slot from MPIDR using `mpidr_hash`.

## Control flow
`__cpu_suspend` saves callee-saved registers, optionally switches to the overflow stack under `CONFIG_VMAP_STACK`, allocates per-CPU save space, resolves the proper `sleep_save_sp` slot using the MPIDR hash on SMP, calls `__cpu_suspend_save()`, then branches to the supplied suspend finisher. If that finisher returns, `cpu_suspend_abort` restores the original stack and returns a forced nonzero status.

Resume begins in `cpu_resume*`, optionally reinstalls hyp stubs, enters masked SVC mode, hashes the current MPIDR to locate the saved context pointer, then loads the physical pgd, virtual stack, and physical resume function. `cpu_resume_mmu` turns the MMU back on from idmap text and returns into `cpu_resume_after_mmu`, which restores CPU exception-bank state, optionally switches TTBR0 away from the idmap for vmap stacks, performs KASAN stack unpoisoning, and returns zero.

## Dependencies
- Save/restore helpers from CPU glue layers and `cpu_do_suspend`/`cpu_do_resume`.
- Structure offsets from `<asm/asm-offsets.h>`.
- MPIDR hash generated in `setup.c`.
- Suspend context allocation from `suspend.c`.

## Integration points
- Called from `suspend.c` and platform suspend code.
- Shares `sleep_save_sp` state with `suspend.c`.
- Cooperates with CPU mode/hyp setup and MMU/idmap infrastructure.

## Risks
- Suspend/resume assembly is extremely sensitive to stack validity, physical vs virtual addresses, and CPU mode state.
- MPIDR hash mismatches would resume from the wrong saved context.
- Vmap-stack and LPAE conditionals make the resume path configuration-heavy.

## Test/build signals
- Config-sensitive to `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_ARM_VIRT_EXT`, `CONFIG_VMAP_STACK`, `CONFIG_KASAN`, `CONFIG_MCPM`, and `CONFIG_ARM_LPAE`.
- Runtime validation is successful CPU suspend/resume across CPUs without stack corruption or MMU bring-up failures.
