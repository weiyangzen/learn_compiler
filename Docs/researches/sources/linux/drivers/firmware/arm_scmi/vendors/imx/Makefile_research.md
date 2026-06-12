# Research: sources/linux/drivers/firmware/arm_scmi/vendors/imx/Makefile

## Purpose
This Makefile maps i.MX SCMI vendor extension Kconfig symbols to their module objects.

## Important APIs/Data Structures
`obj-$(CONFIG_IMX_SCMI_BBM_EXT) += imx-sm-bbm.o`

`obj-$(CONFIG_IMX_SCMI_CPU_EXT) += imx-sm-cpu.o`

`obj-$(CONFIG_IMX_SCMI_LMM_EXT) += imx-sm-lmm.o`

`obj-$(CONFIG_IMX_SCMI_MISC_EXT) += imx-sm-misc.o`

## Control Flow
Kbuild includes each object when its corresponding Kconfig symbol is enabled as built-in or module.

## Dependencies
The file depends entirely on symbols declared in `vendors/imx/Kconfig`.

## Integration Points
It ties the NXP i.MX SCMI vendor protocol implementations into the kernel build next to the standard SCMI protocol tree.

## Risks
There is no object grouping or shared helper object here; common logic must be duplicated or moved elsewhere if vendor protocols grow. A symbol/file mismatch would silently omit or misbuild one extension.

## Test/Build Signals
Build each i.MX extension individually and together. Module output names should match the object names listed in Kconfig help.
