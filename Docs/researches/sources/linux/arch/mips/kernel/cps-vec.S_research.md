# Research: sources/linux/arch/mips/kernel/cps-vec.S

## Purpose
Implements low-level MIPS Coherent Processing System core boot, exception vectors, MT/VP bring-up, cache initialization, and optional CPU suspend-state save/restore in assembly.

## Important APIs/Data Structures
Important entry points are `mips_cps_core_boot`, the BEV exception stubs `excep_tlbfill`/`excep_xtlbfill`/`excep_cache`/`excep_genex`/`excep_intex`/`excep_ejtag`, `mips_cps_core_init`, `mips_cps_get_bootcfg`, `mips_cps_boot_vpes`, `mips_cps_cache_init`, and optional `mips_cps_pm_save` / `mips_cps_pm_restore`.

## Control Flow
On core boot the code establishes coherence and cache state, sets the KSEG0 CCA, performs EVA initialization, finds the current core/VPE boot configuration, optionally configures MT VPE/TC state, boots additional VPEs or halts offline ones, and finally jumps to the configured C entry point. Separate BEV vectors can dump early exception information, while PM helpers save and restore static CPU state around suspend.

## Dependencies
Depends on CPS, CM/CPC, MT, EVA, PM, and asm-offset infrastructure, plus external boot-configuration data structures and optional serial dump support from `cps-vec-ns16550.S`.

## Integration Points
This file is central to CPS SMP bring-up and very early exception handling. It forms the assembly bridge from reset/BEV context into coherent C code for each core or VPE.

## Risks
This code runs before normal kernel services and manipulates coherence, cache, MT, and suspend state directly. Errors here usually cause silent boot hangs, broken secondary startup, or unrecoverable resume failures.

## Test/Build Signals
Build signal is successful assembly under the relevant CPS/MT/PM configs. Runtime confidence comes from reliable CPS secondary CPU boot, early exception diagnostics, and suspend/resume on CPS systems.
