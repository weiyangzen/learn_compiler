# Research: sources/linux/drivers/firmware/imx/Kconfig

## Purpose
Defines build-time options for NXP i.MX firmware IPC drivers: DSP doorbell IPC, legacy SCU firmware RPC, and SCMI protocol wrapper drivers.

## Important APIs/data structures
Symbols are `IMX_DSP`, `IMX_SCU`, `IMX_SCMI_CPU_DRV`, `IMX_SCMI_LMM_DRV`, and `IMX_SCMI_MISC_DRV`.

## Control flow
Kconfig dependencies decide whether mailbox-based or SCMI-based firmware drivers are buildable. SCMI wrapper drivers default to enabled on `ARCH_MXC`.

## Dependencies
`IMX_DSP` and `IMX_SCU` depend on `IMX_MBOX`; `IMX_SCU` selects `SOC_BUS`; SCMI drivers depend on `ARCH_MXC || COMPILE_TEST`.

## Integration points
Feeds the i.MX firmware Makefile and exposes firmware APIs used by SoC, CPU, LMM, MISC, DSP, IRQ, RM, and PM clients.

## Risks
The legacy SCU and SCMI stacks target different firmware interfaces; enabling the wrong stack for a platform will lead to probe deferral or missing exported services.

## Test/build signals
Build matrix should cover built-in and module forms where the symbols are tristate, plus `COMPILE_TEST` for SCMI wrappers.
