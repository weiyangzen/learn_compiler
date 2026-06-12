# Research: sources/linux/sound/soc/fsl/fsl_sai.c

## Purpose

This file implements the Freescale/NXP SAI ALSA SoC CPU DAI driver. It binds SAI hardware instances from device tree, exposes playback/capture DAIs, configures audio formats, clocks, TDM slots, DMA FIFO addresses, multi-dataline routing, timestamp controls, interrupts, and runtime power management for several VF610/i.MX SoC variants.

## Important APIs/Data Structures

- `struct fsl_sai` is the per-device state: platform device, regmap, bus/MCLK/PLL clocks, DMA parameters, dataline configuration, pinctrl state, synchronous-mode flags, mclk stream users, SoC data, version/parameter registers, and rate constraints.
- `struct fsl_sai_soc_data` describes SoC differences such as `use_imx_pcm`, `use_edma`, FIFO depth, pin count, register offset, maximum register, MCLK behavior, and max burst sizes.
- `fsl_sai_dai_template[]` defines three DAI personalities: combined `sai-tx-rx`, playback-only `sai-tx`, and capture-only `sai-rx`.
- DAI ops include `fsl_sai_set_dai_fmt*`, `fsl_sai_set_dai_sysclk`, `fsl_sai_set_dai_bclk_ratio`, `fsl_sai_set_dai_tdm_slot*`, `fsl_sai_hw_params`, `fsl_sai_hw_free`, `fsl_sai_trigger`, and `fsl_sai_startup`.
- Regmap callbacks `fsl_sai_readable_reg`, `fsl_sai_volatile_reg`, and `fsl_sai_writeable_reg` define the cached MMIO register surface.
- Timestamp mixer controls are added through helper macros from `fsl_utils.h` when `FSL_SAI_VERID_TSTMP_EN` is present.

## Control Flow

Probe allocates `struct fsl_sai`, maps MMIO, selects the correct regmap defaults based on `reg_offset`, obtains bus/MCLK/PLL clocks, constrains rates using available PLL clocks, detects multi-FIFO DMA from the `dmas` property, parses `fsl,dataline`, requests the IRQ, copies DAI templates, applies synchronous/asynchronous DT policy, sets optional MCLK output routing, initializes runtime PM, reads version/parameter registers, registers either `imx_pcm_dma` or dmaengine PCM, and registers the component/DAIs.

At stream startup the driver applies period-size constraints for eDMA and rate constraints based on whether the stream is clock consumer or provider. `hw_params` calculates slots, slot width, pin count, dataline type, BCLK, pinctrl state, MCLK source/divider, DMA FIFO address, SDMA multi-FIFO peripheral configuration, watermarks, FIFO combine mode, TRCE mask, frame size, sync width, word widths, bit position, and channel mask registers. `trigger` programs synchronous bits, enables/disables DMA request and transmitter/receiver enable bits, and uses `fsl_sai_config_disable` for orderly disable/reset. Runtime suspend disables active MCLKs and bus clock, enables regcache-only mode, and removes PM QoS when needed; resume enables clocks, resets TX/RX, syncs regcache, and handles MCLK-with-TERE hardware behavior.

## Dependencies

The driver depends on Linux common clock, regmap, pinctrl, PM runtime, PM QoS, platform IRQ/resource APIs, device tree properties, ALSA SoC DAI/component APIs, dmaengine PCM, i.MX PCM helpers, SDMA peripheral configuration, and optional SCMI/i.MX syscon controls for MCLK/audmix cases. It includes `fsl_sai.h`, `fsl_utils.h`, and `imx-pcm.h`.

## Integration Points

Device tree compatible strings select `fsl_sai_soc_data` for VF610, i.MX6, i.MX7ULP, i.MX8, i.MX9, and i.MX95 variants. Machine drivers interact through standard ASoC DAI ops for format, sysclk, TDM slots, BCLK ratio, and PCM params. DMA integration is via `snd_soc_dai_init_dma_data`, `devm_snd_dmaengine_pcm_register`, or `imx_pcm_dma_init`. Controls for timestamp counters integrate with ALSA mixer controls and runtime PM-safe helper wrappers. Pinctrl states named `default`, `pcm_b2m`, `dsd`, and `dsd512` are selected dynamically by computed BCLK and PDM/DSD mode.

## Risks

Clock derivation is sensitive to available MCLK rates, PLL parent choice, version support for 1:1 BCLK ratio, and synchronous direction. Bad `fsl,dataline` masks or sparse dataline layouts can produce unsupported channel mappings or wrong FIFO DMA addresses. Multi-FIFO DMA assumes SDMA script support and carefully tuned watermarks. Register defaults are modified globally in `fsl_sai_regmap_config` during probe based on `reg_offset`, which is safe for normal single-probe sequencing but is a shared static configuration. Runtime PM and mixer controls rely on regcache correctness around volatile timestamp/status registers. Hardware-specific workarounds such as MCLK-with-TERE and software reset on disable are critical for avoiding missing frame clocks or channel swaps.

## Test/Build Signals

Build coverage comes from compiling the ALSA SoC FSL SAI driver with matching `CONFIG_SND_SOC_FSL_SAI`, i.MX PCM DMA, dmaengine, regmap, PM runtime, and SoC clock/pinctrl support. Runtime validation should exercise playback and capture, asynchronous and synchronous DT modes, master and consumer clocking, common sample rates from 8 kHz through high-rate DSD-style modes, TDM slot masks, multi-dataline and PDM configurations, suspend/resume, and timestamp ALSA controls. Useful failure signals include `failed to derive required Tx/Rx rate`, `channel not supported`, pinctrl selection errors, IRQ frame/FIFO errors, and regcache or clock enable failures.
