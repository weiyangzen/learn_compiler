# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-pcm.c

## Purpose

`mt8189-afe-pcm.c` is the MT8189 AFE platform PCM driver. It exposes the memory-interface front-end DAIs, owns the shared PCM hardware constraints, maps memifs to register descriptors and IRQ descriptors, services period interrupts, initializes regmap and runtime PM, and registers all MT8189 AFE sub-DAIs through the ADDA, I2S, PCM, TDM, and memif registration callbacks.

## Important APIs/Data Structures

- `mt8189_afe_hardware` defines ALSA PCM capabilities: mmap/interleaved/no-period-wakeup, `S16_LE`, `S24_LE`, `S32_LE`, period byte limits, period count limits, and a 256 KiB max buffer.
- `mt8189_memif_dai_driver[]` describes the FE CPU DAIs for DL, VUL, CM, ETDM capture, HDMI, and multi-channel memory interfaces using the `MT8189_FE_DAI_PLAYBACK` and `MT8189_FE_DAI_CAPTURE` macros.
- `memif_data[MT8189_MEMIF_NUM]` maps each memif ID to base/current/end/control registers, format fields, enable bits, channel controls, and pbuf controls through `MT8189_DL_MEMIF`, `MT8189_MULTI_DL_MEMIF`, and `MT8189_UL_MEMIF`.
- `irq_data[MT8189_IRQ_NUM]` maps normal AFE IRQs and the custom TDM IRQ to count, sample-rate, enable, and clear registers.
- `memif_irq_usage[]` provides initial memif-to-IRQ bindings; all memifs are marked `const_irq` during probe.
- `mt8189_afe_regmap_config` builds a 32-bit flat regmap cache and relies on `mt8189_is_volatile_reg()` to exclude status, monitor, current-pointer, IRQ, and selected control registers from caching.
- Component entry points are `mt8189_afe_component_probe()`, `mt8189_afe_pcm_open()`, `mtk_afe_pcm_new`, `mt8189_afe_pcm_free()`, and `mtk_afe_pcm_pointer`.

## Control Flow

Probe starts in `mt8189_afe_pcm_dev_probe()`: it sets a 34-bit DMA mask, attaches reserved memory if available, allocates `mtk_base_afe` and `mt8189_afe_private`, maps the AFE MMIO resource, initializes clocks, allocates memif and IRQ arrays, requests the platform IRQ, and initializes `afe->sub_dais`. It then invokes `mt8189_dai_adda_register()`, `mt8189_dai_i2s_register()`, `mt8189_dai_pcm_register()`, `mt8189_dai_tdm_register()`, and local `mt8189_dai_memif_register()`, combines those sub-DAIs, assigns AFE callbacks, enables runtime PM, initializes regmap while clocks are on, applies `mt8189_cg_patch`, enables MCU IRQ visibility, moves regmap into cache-only state, and registers the ASoC component.

FE startup stores `memif->substream`, applies buffer-step and integer-period constraints, installs `mt8189_afe_hardware`, and can dynamically acquire an IRQ if `irq_usage` is negative. Shutdown clears the substream and releases dynamic IRQs for non-constant IRQ users. HW params record CM sample rate and channel count for CM-related capture memifs before delegating to `mtk_afe_fe_hw_params()`.

Trigger start/resume enables the memif, delays briefly for low-latency capture, programs the IRQ period count and sample-rate field, and enables the IRQ. Trigger stop/suspend disables the memif, disables the IRQ, and toggles clear/miss-clear bits after reading the IRQ clear register. The top-level IRQ handler masks hardware status by MCU-enable bits, calls `snd_pcm_period_elapsed()` for substreams whose assigned IRQ fired, warns if handling exceeds 5 ms, and clears normal or custom IRQ status.

Runtime suspend disables the AFE main clock, waits for engine monitor idle, clears all IRQ status, drops the audio 26 MHz request, marks regmap cache dirty/cache-only, and disables register-read/write clocks. Runtime resume enables register clocks, syncs regcache, requests audio 26 MHz, enables CBIP config, forces CPU 8_24 alignment behavior, and enables the AFE main clock.

## Dependencies

This file depends on Linux DMA, OF, reserved memory, runtime PM, regmap, IRQ, and ALSA SoC APIs. Local dependencies are `mt8189-afe-clk.h`, `mt8189-afe-common.h`, `mt8189-interconnection.h`, `../common/mtk-afe-fe-dai.h`, and `../common/mtk-afe-platform-driver.h`. It also depends on register and enum definitions supplied transitively by the MT8189 headers.

## Integration Points

The platform driver binds to `mediatek,mt8189-afe-pcm`. Its component is named `AFE_PCM_NAME`, which machine drivers and FE helper code use to find the AFE component. It registers the combined DAI set consumed by `mt8189-nau8825.c` FE/BE links: memif CPU DAIs such as `DL0`, `UL0`, `HDMI`, `UL_CM0`, and backend CPU DAIs registered by sibling files. It also publishes function pointers through `mtk_base_afe` for common helpers: `memif_fs`, `irq_fs`, `get_dai_fs`, `get_memif_pbuf_size`, runtime PM callbacks, and hardware limits.

## Risks

- `memif_irq_usage[]` contains a `TODO: verify each memif & irq`, so incorrect static IRQ mappings could produce missing or misrouted period elapsed notifications.
- IRQ clearing uses read-then-XOR with clear masks. If register semantics differ from the assumed toggle behavior, stale or missed interrupt flags are possible.
- `mt8189_rate_transform()` falls back to 48 kHz encoding for invalid rates after warning; unsupported rates may silently run at the wrong hardware selector if callers fail to reject them earlier.
- CM update calculation divides by `rate` and `ch / 2`; it assumes nonzero rate and at least two channels for update mode.
- The IRQ handler logs an error and returns `IRQ_NONE` if both normal and custom status paths appear empty; noisy shared/late IRQ conditions could produce error spam.
- Regmap volatile coverage is large and manual; missing a volatile status/current register can corrupt runtime behavior after cache sync, while over-marking writable controls can lose cached power-off writes.

## Test/Build Signals

Build coverage should include the MT8189 ASoC platform driver and all sibling DAI registrations because probe references their exported register functions. Runtime smoke tests should exercise playback/capture FE open, hw_params, trigger start/stop, suspend/resume, and period interrupts for normal memifs and HDMI/custom IRQ. Useful signals include successful device-tree bind to `mediatek,mt8189-afe-pcm`, successful `devm_snd_soc_register_component()`, valid `/proc/asound` PCM devices, period elapsed progress during `aplay`/`arecord`, and no runtime PM regcache or IRQ clear warnings in dmesg.
