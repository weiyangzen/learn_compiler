# Research: sources/linux/sound/soc/mediatek/mt2701/mt2701-afe-pcm.c

## Purpose
This file implements the MT2701 ALSA SoC AFE platform driver: PCM hardware capabilities, FE/BE DAI definitions, I2S and BT MRG DAI operations, DAPM routing, memif/IRQ register metadata, interrupt handling, runtime PM, and platform probe/remove.

## Important APIs/Data Structures
- `mt2701_afe_hardware` defines PCM mmap/interleaved formats, period limits, and buffer size.
- `mt2701_afe_i2s_rates[]` maps sample rates to hardware FS values.
- `mt2701_afe_pcm_dais[]` defines FE memifs (`PCMO0`, `PCM_multi`, `PCM0`, `PCM1`, BT DL/UL) and BE DAIs (`I2S0`-`I2S3`, `MRG BT`).
- DAI ops include `mt2701_single_memif_dai_ops`, `mt2701_dlm_memif_dai_ops`, `mt2701_afe_i2s_ops`, and `mt2701_btmrg_ops`.
- DAPM widgets/routes describe the AFE interconnect between DL/UL memifs, I/O mixers, I2S pins, and BT paths.
- `memif_data_array[]` and IRQ data describe register offsets, FS fields, enable bits, and IRQ programming for generic AFE helpers.

## Control Flow
Probe allocates `mtk_base_afe` and `mt2701_afe_private`, initializes clocks, maps registers, allocates memif/IRQ state, requests IRQ, registers the AFE platform and DAI components, and enables runtime PM. FE startup delegates to generic helpers with MT2701 constraints around single-DL versus multichannel DLM. I2S startup enables MCLK, prepare configures MCLK/ASRC/I2S registers and occupancy, and shutdown disables paths. BT MRG startup enables its clock, `hw_params` configures 8/16 kHz mode, and shutdown disables the interface when both directions are idle.

## Dependencies
The file depends on MT2701 common/register/clock headers, Linux delay/module/of/PM APIs, `mtk-afe-platform-driver.h`, and `mtk-afe-fe-dai.h`. It relies heavily on regmap and ALSA DPCM/DAPM infrastructure.

## Integration Points
Machine drivers bind to the DAI names defined here. Clock helpers from `mt2701-afe-clock-ctrl.c` are used during PM and BE stream operations. Generic MediaTek AFE helpers consume the memif and IRQ metadata for buffer programming and interrupt handling.

## Risks
I2S occupancy and enable counters are manually maintained and can leak clocks if startup/prepare/shutdown ordering diverges. `mt2701_i2s_path_enable()` does not check the return from `mt2701_afe_enable_i2s()`. Rate conversion returns `-EINVAL`, so callers need to reject unsupported rates before programming registers. The DLM path temporarily enables agents for multiple DL memifs and must restore them during shutdown.

## Test/Build Signals
Build signals include successful compilation with clock-control and common AFE helpers. Runtime signals include platform probe success for compatible MT2701 audio nodes, clean IRQ period elapsed callbacks, runtime PM resume/suspend without clock errors, and successful playback/capture through single, multichannel, I2S, and BT routes.
