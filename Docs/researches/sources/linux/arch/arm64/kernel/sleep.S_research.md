# Research: sources/linux/arch/arm64/kernel/sleep.S

## Purpose
- Implements the low-level arm64 CPU suspend and resume assembly path.
- Saves callee-saved registers and stack state before firmware-assisted suspend, then reconstructs CPU state after reset-style resume.

## Important APIs/Data Structures
- `__cpu_suspend_enter` saves `x19-x29`, `lr`, and `sp` into `struct sleep_stack_data`.
- `cpu_resume` is the idmap-mapped resume entry that reinitializes EL/MMU state before branching to `_cpu_resume`.
- `sleep_save_stash` is indexed by an MPIDR hash so each CPU can find its saved context after resume.
- `mpidr_hash` and `compute_mpidr_hash` encode the per-CPU stash lookup.

## Control Flow
- `__cpu_suspend_enter` stores register state, hashes `mpidr_el1`, publishes the `sleep_stack_data` pointer in `sleep_save_stash`, then calls `cpu_do_suspend`.
- On successful suspend, control later re-enters through `cpu_resume` in `.idmap.text`, which performs `init_kernel_el`, `__cpu_setup`, enables the MMU, and jumps to `_cpu_resume`.
- `_cpu_resume` recomputes the MPIDR hash, reloads the saved context pointer, restores `sp`, calls `cpu_do_resume`, then restores saved registers and returns `0` to distinguish resume from the original suspend path.

## Dependencies
- Includes `asm-offsets.h`, `assembler.h`, and `asm/smp.h` for structure offsets, helper macros, and MPIDR hashing metadata.
- Calls external C/assembly helpers such as `cpu_do_suspend`, `cpu_do_resume`, `__cpu_setup`, `__enable_mmu`, `finalise_el2`, and optional KASAN stack unpoisoning.

## Integration Points
- Paired directly with `arch/arm64/kernel/suspend.c`, which allocates and manages `sleep_save_stash`.
- Depends on platform suspend code eventually returning through the reset/resume vector that lands in `cpu_resume`.
- Uses the generic CPU context layout defined by suspend headers, so offset mismatches would break resume immediately.

## Risks
- Resume correctness depends on MPIDR hash stability and exact structure offsets; either mismatch corrupts the context lookup.
- This code runs during MMU-off and early-MMU-on transitions, so ordering bugs are hard to diagnose and often fatal.
- The stash slot is global shared state; stale or duplicate MPIDR mapping would resume the wrong context.

## Test/Build Signals
- The file places `cpu_resume` in `.idmap.text`, which is a strong signal that linker placement is part of the contract.
- Symbol names `__cpu_suspend_enter`, `cpu_resume`, and `_cpu_resume` are externally consumed by the arm64 suspend path.
- Optional `CONFIG_KASAN` handling shows this file must build against multiple debug feature combinations.
