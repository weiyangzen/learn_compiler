# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/Kconfig

## Purpose
This Kconfig file defines NXP i.MX SCMI vendor protocol extension modules for BBM, CPU, LMM, and MISC support.

## Important APIs/Data Structures
`IMX_SCMI_BBM_EXT` enables the i.MX BBM extension for RTC and button features.

`IMX_SCMI_CPU_EXT` enables the i.MX CPU protocol extension and depends on `IMX_SCMI_CPU_DRV`.

`IMX_SCMI_LMM_EXT` enables the i.MX Logical Machine protocol extension and depends on `IMX_SCMI_LMM_DRV`.

`IMX_SCMI_MISC_EXT` enables miscellaneous i.MX System Manager controls and depends on `IMX_SCMI_MISC_DRV`.

All entries depend on `ARM_SCMI_PROTOCOL` or `COMPILE_TEST && OF`, and default to `y` on `ARCH_MXC`.

## Control Flow
The menu presents each vendor protocol as a tristate. Selected symbols are consumed by the adjacent Makefile to build module objects.

## Dependencies
The file depends on the SCMI protocol core, OF support for compile testing, architecture symbol `ARCH_MXC`, and i.MX consumer driver symbols for CPU, LMM, and MISC extensions.

## Integration Points
The selected extension modules register vendor SCMI protocols using `module_scmi_protocol()` and NXP i.MX vendor identifiers in the implementation files.

## Risks
Defaulting to enabled on `ARCH_MXC` can include vendor protocols even when firmware does not expose them. Additional driver dependencies for CPU/LMM/MISC mean the protocol modules are tied to corresponding consumer stacks.

## Test/Build Signals
Build matrix should cover each symbol as module and built-in where dependencies allow, plus `COMPILE_TEST && OF`. Expected module names are `imx-sm-bbm`, `imx-sm-cpu`, `imx-sm-lmm`, and `imx-sm-misc`.
