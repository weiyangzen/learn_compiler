# Research: sources/linux/sound/soc/sof/imx/Kconfig

## Purpose
Defines SOF support for NXP i.MX audio DSP platforms and selects shared i.MX SOF infrastructure.

## Important APIs/Data Structures
Key symbols are `SND_SOC_SOF_IMX_TOPLEVEL`, `SND_SOC_SOF_IMX_COMMON`, `SND_SOC_SOF_IMX8`, and `SND_SOC_SOF_IMX9`.

## Control Flow
The top-level option depends on ARM64 or compile testing and SOF OF enumeration. i.MX8 and i.MX9 platform options select `SND_SOC_SOF_IMX_COMMON`, which selects SOF core, OF device support, IPC3, Xtensa, and compressed stream support.

## Dependencies
i.MX8 depends on `IMX_SCU` and `IMX_DSP`. i.MX9 depends on `IMX_DSP` and `IMX_SCMI_LMM_DRV`.

## Integration Points
The symbols drive `sof/imx/Makefile` module inclusion and use the SOF OF bus wrapper.

## Risks
The common option selects compress support for all i.MX SOF platforms, so compressed-stream code must build even when unused by a board.

## Test/Build Signals
Build configs should produce common i.MX helpers plus selected i.MX8 or i.MX9 platform modules.
