# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-afe-pcm.c

## Purpose

This is the MT8365 ASoC AFE platform driver core. It registers the platform component, combines sub-DAIs, describes memory interfaces and IRQs, implements FE PCM operations, manages SRAM versus allocated DMA buffers, handles AFE interrupts, initializes audio routing defaults, and saves/restores selected registers across power management transitions.

## Important APIs/Data Structures

- `mt8365_afe_backup_list[]` lists registers saved on suspend and restored on resume.
- `mt8365_afe_hardware` and `mt8365_hostless_hardware` define ALSA PCM buffer, period, mmap, and interleaving constraints.
- `mt8365_afe_fs_rates[]`, `mt8365_afe_fs_timing()`, `mt8365_afe_rate_supported()`, and `mt8365_afe_channel_supported()` translate or validate rates/channels for selected backends.
- FE ops are grouped in `mt8365_afe_fe_dai_ops`: startup, shutdown, hw_params, hw_free, prepare, and trigger.
- `mt8365_memif_dai_driver[]` declares FE DAIs (`DL1`, `DL2`, `TDM_OUT`, `AWB`, `VUL`, `VUL2`, `VUL3`, `TDM_IN`) plus hostless FM and `HW_GAIN1`.
- DAPM controls/widgets/routes model the internal I/O matrix, AIN mux, VUL2 input mux, CM2 source mux, hostless FM path, and hardware gain path.
- `memif_data[]` maps each memif ID to base/current/end registers, FS fields, mono fields, high-definition format fields, enable bits, and optional MSB fields.
- `irq_data[]` and `memif_specified_irqs[]` bind memifs to fixed MCU IRQ lines.
- `mt8365_afe_pcm_dev_probe()` allocates `mtk_base_afe`, maps MMIO/SRAM, initializes clocks, regmap, IRQs, sub-DAIs, runtime PM, and component registration.

## Control Flow

Probe allocates base/private state, maps the main MMIO resource and optional SRAM resource, initializes clocks, creates an MMIO regmap, allocates memif/IRQ arrays, requests the platform IRQ, registers sub-DAIs through callback functions, combines them through common MediaTek AFE infrastructure, assigns memif and IRQ metadata, enables runtime PM, temporarily opens the AFE top CG for register access, sets the top audio parent to 26 MHz, registers the component, and initializes selected connection registers.

FE startup attaches the substream to the selected memif, applies buffer/period constraints, installs hardware capabilities, and enables the main AFE clock. FE `hw_params` configures CM1 for `VUL2` or CM2 for `TDM_IN` unless bypassed, chooses SRAM when the requested buffer fits, otherwise allocates pages, writes base/end addresses, sets mono and sample-rate fields, and records buffer metadata. FE prepare programs sample format and routes IRQ delivery to MCU. FE trigger toggles channel merge on start/stop before delegating to the common FE trigger helper. FE shutdown detaches the substream and disables the main clock.

The IRQ handler reads MCU IRQ status and enable masks, filters to CPU-enabled IRQs, calls `snd_pcm_period_elapsed()` for memifs whose IRQ bit fired, then writes the clear register. Suspend/resume wrap register backup/restore in main-clock enable/disable.

## Dependencies

The file depends on ALSA SoC/PCM APIs, Linux platform device, IRQ, DMA, runtime PM, regmap, and OF resource helpers. It depends on MT8365 shared headers for IDs/private state and on MT8365 clock helpers for register access sequencing. It calls common MediaTek AFE helpers for FE triggering, sub-DAI combination, and platform component registration.

## Integration Points

- Clock integration comes through `mt8365_afe_init_audio_clk()`, main clock helpers, and top CG helpers.
- DAI integration comes through `mt8365_dai_pcm_register`, `mt8365_dai_i2s_register`, `mt8365_dai_adda_register`, `mt8365_dai_dmic_register`, and local memif registration.
- ADDA and DMIC routes connect into the shared DAPM I/O endpoints defined here.
- Machine drivers bind to the component and DAI names registered by this file and its sub-DAI callbacks.
- Runtime PM and system sleep depend on the backup list and main-clock helpers to make register access valid.

## Risks

- Fixed enum ordering is critical: memif, IRQ, BE, and DAI arrays are indexed by IDs defined in the shared header.
- CM1/CM2 configuration and mux state are controlled by shared fields and a global `mCM2Input`; bad mux selection returns errors or routes reference data incorrectly.
- `hw_params` writes DMA base/end registers using lower 32 bits only, so addressability assumptions must match platform DMA configuration.
- SRAM fallback depends on optional resource mapping; if no SRAM is present, `sram_size` remains zero and all streams allocate pages.
- IRQ handling assumes `memif->substream` is valid for active IRQ users; lifecycle imbalance can produce period callbacks for stale streams.
- Some helper failures are logged but not always fatal, so hardware bring-up needs runtime validation beyond successful probe.

## Test/Build Signals

- Build with `CONFIG_SND_SOC_MT8365` validates link integration with all sub-DAI callbacks in the Makefile object list.
- Probe logs and component registration confirm MMIO, clock, IRQ, regmap, and DAI combination paths.
- Playback/capture tests should cover every memif, SRAM-sized and non-SRAM buffers, 16/24/32-bit formats where advertised, mono/stereo/multichannel modes, and hostless/HW gain paths.
- Suspend/resume tests should check that routes, memif settings, ADDA/I2S state, and IRQ behavior survive register backup/restore.
