# Research: sources/linux/arch/arm/mm/proc-v7.S

## Purpose
This assembly file implements ARMv7-A/R processor bring-up and low-level MMU/cache helpers for the 32-bit ARM Linux port. It provides the processor-specific `struct processor` function bodies used during early boot, reset, idle, suspend/resume, TLB/cache setup, page table programming, and CPU identification.

## Important APIs/Data Structures
- Exported entry points include `cpu_v7_proc_init`, `cpu_v7_proc_fin`, `cpu_v7_reset`, `cpu_v7_do_idle`, `cpu_v7_dcache_clean_area`, `cpu_v7_switch_mm`, `cpu_v7_set_pte_ext`, and suspend hooks when `CONFIG_ARM_CPU_SUSPEND` is enabled.
- `__v7_setup` and the specialized variants such as `__v7_ca9mp_setup`, `__v7_ca15mp_setup`, and `__v7_pj4b_setup` are the core early-init routines that compute the CP15 control register value returned to `head.S`.
- The `__v7_proc` macro builds `proc_info` records in `.proc.info.init`, wiring MIDR masks, hardware capability bits, cache/TLB function tables, and processor-function tables.
- `v7_crval` stores the clear/set masks used to construct SCTLR state.
- Integration-facing tables include references to `v7wbi_tlb_fns`, `v6_user_fns`, and cache function tables such as `v7_cache_fns` or `b15_cache_fns`.

## Control Flow
- Boot-time control enters one of the `__v7_*_setup` labels selected through the `proc_info` table. The specialized entry may invalidate L1, enable SMP/coherency bits, or apply core-specific diagnostic register programming before falling into `__v7_setup_cont`.
- `__v7_setup_cont` inspects MIDR values, dispatches to errata handlers for Cortex-A8/A9/A12/A15/A17, invalidates I-cache and TLBs, programs translation-table registers and memory attributes when `CONFIG_MMU` is set, optionally initializes ThumbEE state, and finally synthesizes the new control-register value.
- Runtime helpers are simple wrappers: `cpu_v7_proc_fin` disables cache/MMU features for shutdown, `cpu_v7_reset` drops the MMU in identity-mapped code then branches to the reset vector or HYP restart path, and `cpu_v7_do_idle` executes `wfi` after a barrier.
- The bottom of the file instantiates many `proc_info` objects mapping specific MIDRs to setup functions and alternative processor-function tables used for branch-predictor hardening or CPU quirks.

## Dependencies
- Includes kernel ARM headers such as `<asm/assembler.h>`, `<asm/pgtable-hwdef.h>`, and local macros from `proc-macros.S`.
- Pulls in either `proc-v7-2level.S` or `proc-v7-3level.S` depending on `CONFIG_ARM_LPAE`, so some helpers are delegated to those included files.
- Uses config gates heavily: `CONFIG_MMU`, `CONFIG_SMP`, `CONFIG_HARDEN_BRANCH_PREDICTOR`, `CONFIG_ARM_ERRATA_*`, `CONFIG_ARM_CPU_SUSPEND`, `CONFIG_CPU_PJ4B`, and endianness/Thumb options.

## Integration Points
- Supplies the assembly implementations whose symbols are referenced from [`sources/linux/arch/arm/mm/proc.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/proc.c).
- Publishes `proc_info` records consumed by CPU detection during ARM boot.
- Connects MMU/TLB setup to the tables defined in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c) and cache/user function tables defined elsewhere in arch/arm/mm.
- The hardening aliases (`cpu_v7_bpiall_*`, `cpu_ca15_*`, etc.) are consumed through `struct processor` selection, not by direct C calls.

## Risks
- The file is highly sensitive to CP15 register semantics, errata coverage, and exact barrier ordering; small edits can create early-boot failures that are hard to debug.
- Behavior varies significantly by configuration and MIDR match, so a change may only break specific cores or only SMP/LPAE/hardening builds.
- The setup path assumes identity-mapped execution and preserved registers across helper calls; violating those calling conventions will corrupt boot state.
- Alias-heavy symbol definitions make it easy to miss that multiple CPU names share one implementation with subtle behavior differences.

## Test/Build Signals
- Build signal is primarily successful assembly and link integration for ARMv7 configurations with and without `CONFIG_ARM_LPAE`, `CONFIG_SMP`, and hardening options.
- Runtime confidence comes from successful early boot on matched cores, correct cache/TLB behavior, suspend/resume operation, and branch-predictor hardening not regressing context switches.
- There are no local unit tests in this file; failures surface as boot hangs, MMU faults, or cache/TLB coherency issues during bring-up.

