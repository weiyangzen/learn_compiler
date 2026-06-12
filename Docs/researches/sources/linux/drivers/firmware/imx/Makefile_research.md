# Research: sources/linux/drivers/firmware/imx/Makefile

## Purpose
Maps i.MX firmware Kconfig symbols to object files.

## Important APIs/data structures
Builds `imx-dsp.o` for DSP IPC, a legacy SCU aggregate from `imx-scu.o misc.o imx-scu-irq.o rm.o imx-scu-soc.o`, and SCMI wrappers `sm-cpu.o`, `sm-misc.o`, and `sm-lmm.o`.

## Control flow
Kbuild includes objects according to configuration values.

## Dependencies
Depends on kbuild variable expansion and the Kconfig symbols in the same directory.

## Integration points
Connects all i.MX firmware source files in this work item to kernel builds.

## Risks
The SCMI lines use `obj-${CONFIG_IMX_SCMI_*}` rather than the usual `obj-$(CONFIG_IMX_SCMI_*)`; that syntax is a notable build-risk signal because it may not expand as intended in standard kbuild.

## Test/build signals
Expected outputs are `imx-dsp`, built-in SCU objects, and SCMI wrapper objects when their config symbols are selected.
