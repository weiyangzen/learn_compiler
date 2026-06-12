# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-afe-pcm.c

## Purpose
Implements the MT8186 AFE platform driver: FE PCM operations, memif and IRQ data tables, regmap setup, runtime PM, interrupt handling, sub-DAI registration, and platform probe for `mediatek,mt8186-sound`.

## Important APIs/Data Structures
- `mt8186_afe_hardware` defines PCM mmap/interleaved capabilities, formats, period limits, and buffer limits.
- FE DAI callbacks: `mt8186_fe_startup()`, `shutdown()`, `hw_params()`, `hw_free()`, `prepare()`, and `trigger()`.
- `mt8186_memif_dai_driver[]` defines playback/capture FE DAIs for DL, VUL, AWB, and related memifs.
- `mt8186_pcm_kcontrols`, DAPM widgets, and DAPM routes expose routing and IRQ/xrun controls.
- `memif_data[MT8186_MEMIF_NUM]` binds each memif to register offsets, enable bits, sample-rate fields, HD alignment fields, pbuf/minlen fields, and MSB registers.
- `irq_data[MT8186_IRQ_NUM]` describes per-IRQ count, fs, enable, and clear registers.
- `memif_irq_usage[]` maps memifs to constant IRQs.
- `mt8186_afe_regmap_config` marks volatile registers and configures a flat 32-bit regcache.

## Control Flow
Probe allocates base AFE and MT8186 private state, initializes reserved memory, maps MMIO, initializes clocks, allocates memif and IRQ arrays, requests the platform IRQ, registers sub-DAI providers through `dai_register_cbs[]`, combines DAIs, resets audiosys, enables runtime PM, initializes regmap while clocks are temporarily active, registers the SoC component, then leaves regmap cache-only until resume. FE startup links a substream to its memif and acquires a dynamic IRQ if needed. Prepare programs IRQ period count and rate. Trigger start enables the memif, handles short-latency capture delay, programs IRQ count/rate, and enables interrupt generation; trigger stop disables the memif, disables the IRQ, and clears pending status. The IRQ handler filters status by MCU-enabled IRQ bits and calls `snd_pcm_period_elapsed()` for matching active memifs.

## Dependencies
- MediaTek common AFE helpers from `mtk-afe-platform-driver.h` and `mtk-afe-fe-dai.h`.
- MT8186 clock, GPIO, common, register, and interconnection definitions.
- Linux DMA, reserved memory, reset, regmap, PM runtime, IRQ, and ALSA SoC frameworks.
- Sub-DAI registration functions supplied by sibling MT8186 source files.

## Integration Points
- Main module/platform-driver entry point for the MT8186 AFE.
- Combines ADDA, I2S, TDM, HW gain, SRC, PCM, hostless, and memif DAIs into one ALSA component.
- Runtime PM calls MT8186 clock helpers and maintains regcache state around AFE hardware power.
- Device tree integration uses compatible `mediatek,mt8186-sound`, an MMIO resource, an IRQ, reset named `audiosys`, clocks, and optional reserved memory.

## Risks
- Memif, DAI, and IRQ table ordering must match enum ordering from the common header.
- Many volatile-register choices affect regcache correctness; caching a monitor or W1C register can break suspend/resume.
- Probe depends on many resources; missing clocks, reset, IRQ, or syscon phandles surface as probe failures or deferred probes.
- IRQ handling assumes status bits align with `irq_en_shift` values in `irq_data`.

## Test/Build Signals
- Build signal is successful linking of the composite MT8186 AFE object with all registration callbacks.
- Probe signal is `mt8186-audio` binding to `mediatek,mt8186-sound` and registering the AFE component.
- Runtime validation should cover FE playback/capture, period interrupts, short-period capture, xrun paths, runtime suspend/resume, and all registered sub-DAI routes.
