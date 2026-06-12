# Research: sources/linux/arch/arm64/mm/proc.S

## Purpose
This assembly file implements low-level ARM64 MMU- and CPU-context procedures that must run outside normal C abstractions. It saves and restores CPU suspend state, replaces TTBR1 through the idmap, rewrites page tables for KPTI, coordinates secondary CPUs while live mappings are repainted, and programs TCR/MAIR/SCTLR state before enabling the MMU.

## Important APIs/Data Structures
- `cpu_do_suspend` and `cpu_do_resume` save and restore `struct cpu_suspend_ctx` register state.
- `idmap_cpu_replace_ttbr1` is the assembly backend for atomic TTBR1 replacement.
- `idmap_kpti_install_ng_mappings` rewrites global kernel mappings to non-global entries under stop-machine control.
- `wait_linear_map_split_to_ptes` parks secondary CPUs while CPU0 splits the linear map.
- `__cpu_setup` returns the initialized `SCTLR_EL1` value after programming `MAIR_EL1`, `TCR_EL1`, optional `TCR2_EL1`, and related state.
- Macros such as `__idmap_cpu_set_reserved_ttbr1`, `kpti_map_pgtbl`, and `kpti_mk_tbl_ng` encode reusable low-level paging operations.

## Control Flow
- Suspend/resume paths read and write privileged registers in a strict order, preserving special state such as pointer-auth keys and optional `TCR2_EL1`.
- TTBR1 replacement temporarily switches to a reserved page table via the idmap, installs the new TTBR1 value, and returns without taking exceptions.
- KPTI rewriting has CPU0 wait for all secondaries, switch to temporary page tables, walk swapper page tables level by level, set `PTE_NG` on global leaf/table entries, publish the result, and signal completion.
- Secondary CPUs uninstall swapper, wait in the idmap, and restore TTBR1 when CPU0 finishes.
- `wait_linear_map_split_to_ptes` uses the same flag-based waiting pattern for the BBML2-related linear-map split workflow.
- `__cpu_setup` invalidates local TLBs, resets control registers, computes TCR/IPS/feature bits, programs MAIR and TCR/TCR2, and returns the final SCTLR template to early boot code.

## Dependencies
- ARM64 assembler helpers, cpufeature patching, system-register definitions, pointer authentication, and kernel page-table constants.
- C-side coordination in `mmu.c`, especially `__cpu_replace_ttbr1()`, KPTI installation, and linear-map splitting.
- Feature-dependent alternatives for VA52, LPA2, TCR2, HAFDBS, and PIE support.

## Integration Points
- This file is the execution backend for several C entry points declared and called from `mmu.c`.
- Suspend/resume hooks integrate with CPU PM and hibernate paths.
- `__cpu_setup` is part of the earliest EL1 bring-up sequence before normal MM code can run.

## Risks
- These routines run with minimal safety nets; ordering, barrier placement, and exception masking are critical.
- KPTI and TTBR1 replacement operate on live translation state, so even small changes can cause hard hangs or silent TLB corruption.
- The file contains feature-conditional register programming paths; mismatches with C-side capability logic are particularly dangerous.
- There is a visible label typo `scondary_cpu_wait` used as a shared wait target; it is intentional here but easy to mishandle during refactors.

## Test/Build Signals
- Build gating comes from configuration options like `CONFIG_CPU_PM` and `CONFIG_UNMAP_KERNEL_AT_EL0`.
- Alternative patch sites and ID register checks are the main runtime feature-selection signals.
- Failures are usually catastrophic rather than logged, so validation tends to happen via boot, suspend/resume, kexec, and KPTI smoke tests.
