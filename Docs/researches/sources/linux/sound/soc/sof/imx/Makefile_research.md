# Research: sources/linux/sound/soc/sof/imx/Makefile

## Purpose
Builds NXP i.MX SOF platform modules and the shared i.MX common helper object.

## Important APIs/Data Structures
Object aggregates are `snd-sof-imx8-y := imx8.o`, `snd-sof-imx9-y := imx9.o`, and `snd-sof-imx-common-y := imx-common.o`.

## Control Flow
`obj-$(CONFIG_SND_SOC_SOF_IMX8)` emits `snd-sof-imx8.o`; `obj-$(CONFIG_SND_SOC_SOF_IMX9)` emits `snd-sof-imx9.o`; `obj-$(CONFIG_SND_SOC_SOF_IMX_COMMON)` emits `imx-common.o`.

## Dependencies
Driven by the i.MX Kconfig symbols and SOF OF support.

## Integration Points
Platform modules import and reuse `sof_imx_ops` and helpers from `imx-common.o`.

## Risks
The `snd-sof-imx-common-y` aggregate is declared, but the object line directly uses `imx-common.o`; this is valid for building the helper object but not a separate module aggregate.

## Test/Build Signals
Successful builds include `imx-common.o` and one or both platform modules depending on configuration.
