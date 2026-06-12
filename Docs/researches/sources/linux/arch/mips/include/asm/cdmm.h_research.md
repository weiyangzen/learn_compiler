# Research: sources/linux/arch/mips/include/asm/cdmm.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: setup_early_fdc_console.
Key structs/enums/typedefs: mips_cdmm_device, device, resource, mips_cdmm_driver, device_driver, mips_cdmm_device_id, bus_type.
Important macros/constants: __ASM_CDMM_H, to_mips_cdmm_device, mips_cdmm_get_drvdata, mips_cdmm_set_drvdata, module_mips_cdmm_driver, builtin_mips_cdmm_driver.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_CDMM_H, to_mips_cdmm_device, mips_cdmm_get_drvdata, mips_cdmm_set_drvdata, module_mips_cdmm_driver, builtin_mips_cdmm_driver.

## Dependencies
Direct includes: linux/device.h, linux/mod_devicetable.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
