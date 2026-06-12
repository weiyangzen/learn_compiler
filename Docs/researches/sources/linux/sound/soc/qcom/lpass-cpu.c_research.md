# Research: sources/linux/sound/soc/qcom/lpass-cpu.c

## Purpose
This file implements the shared Qualcomm LPASS CPU DAI platform logic. It provides MI2S DAI ops, component registration, OF DAI-name translation, regmap accessibility for LPASS/HDMI/RXTX/VA register regions, SD-line parsing, codec DMA resource setup, HDMI bitfield setup, and platform probe/remove/shutdown entry points used by SoC variants.

## Important APIs/data structures
Exported DAI ops are `asoc_qcom_lpass_cpu_dai_ops` and `asoc_qcom_lpass_cpu_dai_ops2`; the second adds channel-map controls for quad playback. Exported platform APIs are `asoc_qcom_lpass_cpu_platform_probe()`, `asoc_qcom_lpass_cpu_platform_remove()`, and `asoc_qcom_lpass_cpu_platform_shutdown()`. Core state is `struct lpass_data` and variant metadata from `struct lpass_variant`.

## Control flow
MI2S startup enables OSR clock and prepares bit clock. `hw_params` programs loopback, WSSRC, bitwidth, playback/capture SD-line mode, mono/stereo flags, and bit-clock rate. Prepare enables LRCLK/BCLK before data flow and tracks `mi2s_was_prepared`; trigger enables/disables stream fields and bit clocks for start/stop transitions; shutdown disables stream fields and unwinds prepared clocks. Platform probe rejects devices where ADSP owns audio resources, allocates state, parses DAI child nodes for HDMI/codec DMA/SD lines, maps needed register windows, initializes regmaps and bitfields, gets clocks, registers the CPU component/DAIs, and registers the LPASS platform PCM.

## Dependencies
Dependencies include regmap MMIO, common clock, OF parsing, ASoC, LPASS register macros, DT binding IDs, HDMI/CDC DMA structures from `lpass.h`, and `asoc_qcom_lpass_platform_register()`.

## Integration points
Per-SoC files such as `lpass-apq8016.c` supply the `lpass_variant` used here. `lpass-hdmi.c` consumes HDMI bitfields initialized here, and `lpass-cdc-dma.c` consumes RXTX/VA DMA control fields and clocks initialized here. Machine drivers refer to DAIs via OF phandle args translated by `asoc_qcom_of_xlate_dai_name()`.

## Risks
Variant DAI driver structures may be modified in probe based on DT SD-line mode, so shared static variant data must not be reused unsafely across incompatible instances. Clock enable accounting is split across prepare, trigger, and shutdown, requiring careful pairing. Regmap accessible callbacks are lengthy and easy to desynchronize from variant register macros. Probe returns `-EBUSY` if `qcom,adsp` exists, which is expected when DSP firmware owns resources.

## Test/build signals
Build requires LPASS CPU/platform headers and variant providers. Runtime validation should cover MI2S 16/24/32-bit formats, 1/2/4/6/8 channel SD-line modes, quad channel-map controls, HDMI port enable resources, CDC DMA resources, deprecated APQ8016 compatible warning, and clean variant exit on remove/shutdown.
