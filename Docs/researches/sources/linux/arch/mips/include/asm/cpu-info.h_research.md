# Research: sources/linux/arch/mips/include/asm/cpu-info.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: cpu_cluster, cpu_core, cpu_vpe_id, cpus_are_siblings, cpu_asid_inc, cpu_asid_mask, set_cpu_asid_mask.
Key structs/enums/typedefs: cache_desc, guest_info, cpuinfo_mips, seq_file, notifier_block, proc_cpuinfo_notifier_args.
Important macros/constants: __ASM_CPU_INFO_H, MIPS_CACHE_NOT_PRESENT, MIPS_CACHE_VTAG, MIPS_CACHE_ALIASES, MIPS_CACHE_IC_F_DC, MIPS_IC_SNOOPS_REMOTE, MIPS_CACHE_PINDEX, NUM_WATCH_REGS, current_cpu_data, raw_current_cpu_data, boot_cpu_data, cpu_name_string.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_CPU_INFO_H, MIPS_CACHE_NOT_PRESENT, MIPS_CACHE_VTAG, MIPS_CACHE_ALIASES, MIPS_CACHE_IC_F_DC, MIPS_IC_SNOOPS_REMOTE, MIPS_CACHE_PINDEX, NUM_WATCH_REGS.

## Dependencies
Direct includes: linux/cache.h, linux/types.h, asm/mipsregs.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
