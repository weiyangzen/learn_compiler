# Research: sources/linux/arch/mips/include/asm/bootinfo.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: plat_swiotlb_setup.
Key structs/enums/typedefs: loongson2ef_machine_type, ingenic_machine_type.
Important macros/constants: _ASM_BOOTINFO_H, MACH_UNKNOWN, MACH_DSUNKNOWN, MACH_DS23100, MACH_DS5100, MACH_DS5000_200, MACH_DS5000_1XX, MACH_DS5000_XX, MACH_DS5000_2X0, MACH_DS5400, MACH_DS5500, MACH_DS5800.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_BOOTINFO_H, MACH_UNKNOWN, MACH_DSUNKNOWN, MACH_DS23100, MACH_DS5100, MACH_DS5000_200, MACH_DS5000_1XX, MACH_DS5000_XX.

## Dependencies
Direct includes: linux/types.h, asm/setup.h, linux/libfdt.h, linux/of_fdt.h.
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Incorrect memory classification here would corrupt ownership boundaries between firmware-reserved memory and kernel-managed RAM.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
