# Research: sources/linux/arch/mips/include/asm/bmips.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: register_bmips_smp_ops, bmips_read_zscm_reg, bmips_write_zscm_reg.
Key structs/enums/typedefs: plat_smp_ops.
Important macros/constants: _ASM_BMIPS_H, BMIPS_GET_CBR, BMIPS_RAC_CONFIG, BMIPS_RAC_ADDRESS_RANGE, BMIPS_RAC_CONFIG_1, BMIPS_L2_CONFIG, BMIPS_LMB_CONTROL, BMIPS_SYSTEM_BASE, BMIPS_PERF_GLOBAL_CONTROL, BMIPS_PERF_CONTROL_0, BMIPS_PERF_CONTROL_1, BMIPS_PERF_COUNTER_0.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_BMIPS_H, BMIPS_GET_CBR, BMIPS_RAC_CONFIG, BMIPS_RAC_ADDRESS_RANGE, BMIPS_RAC_CONFIG_1, BMIPS_L2_CONFIG, BMIPS_LMB_CONTROL, BMIPS_SYSTEM_BASE.

## Dependencies
Direct includes: linux/compiler.h, linux/linkage.h, asm/addrspace.h, asm/mipsregs.h, asm/hazards.h, linux/cpumask.h, asm/r4kcache.h, asm/smp-ops.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
