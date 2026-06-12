# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-afe-pcm.c

## Purpose
- Implements the MT8195 AFE PCM platform driver, including FE memory-interface DAIs, IRQ handling, regmap setup, runtime PM, reset, and component registration.
- Provides the shared sample-rate timing conversion used by other MT8195 audio DAI files through `mt8195_afe_fs_timing()`.
- Acts as the aggregation point for ADDA, ETDM, PCMIF, and MEMIF sub-DAI registration before publishing the combined ASoC component.

## Important APIs/Data Structures
- `mt8195_afe_fs_timing()` maps 8 kHz through 384 kHz rates, including 44.1 kHz family values, to hardware timing codes.
- `mt8195_afe_hardware` defines FE PCM capabilities: mmap/interleaved access, 16/24/32-bit formats, period limits, and a 512 KiB maximum buffer.
- `mt8195_memif_dai_driver[]` exposes DL2, DL3, DL6, DL7, DL8, DL10, DL11, UL1, UL2, UL3, UL4, UL5, UL6, UL8, UL9, and UL10 front-end DAIs.
- `memif_data[]` maps each MEMIF ID to base/current/end registers, sample-rate fields, enable bits, channel fields, and MSB address registers.
- `irq_data_array[]` maps AFE and ASYS IRQ IDs to enable, clear, status, count, and sample-rate fields.
- `mt8195_afe_memif_const_irqs[]` fixes each MEMIF to one IRQ, avoiding dynamic IRQ allocation at runtime.
- `mt8195_afe_cm[]` describes the three channel-merge blocks used by UL9, UL2, and UL10.
- `mt8195_afe_regmap_config` marks many monitor/status/current-pointer registers volatile and uses a flat 32-bit regmap cache.

## Control Flow
- Probe initializes reserved memory and 33-bit DMA, allocates `struct mtk_base_afe` plus MT8195 private data, maps MMIO, initializes clocks, resets the `audiosys` block, and initializes locks.
- It allocates IRQ and MEMIF arrays, assigns `memif_data[]` and constant IRQ usage, requests the platform IRQ, then invokes sub-DAI registration callbacks for ADDA, ETDM, PCMIF, and MEMIF.
- `mtk_afe_combine_sub_dai()` merges all sub-DAIs, then the driver wires hardware capabilities, `memif_fs`, `irq_fs`, and runtime PM callbacks into the AFE object.
- During regmap setup, probe temporarily bypasses runtime register gating, resumes the device, initializes regmap defaults from hardware, applies clock-gate patches, registers the ASoC component, writes register defaults, then suspends and marks the regcache dirty.
- FE startup prepares paired DL8/DL10 clocks when either paired MEMIF is opened, applies a 64-byte buffer alignment constraint, and limits DL7 period size.
- FE hw_params configures channel merge and per-MEMIF channel count before delegating base MEMIF programming to common code.
- FE trigger toggles channel-merge enable bits, delegates trigger handling to common code, then enables or disables paired DL8/DL10 clocks in hardware order.
- The IRQ handler reads `AFE_IRQ_STATUS` and `AFE_IRQ_MASK`, filters to CPU-visible IRQs, calls `snd_pcm_period_elapsed()` for active MEMIF streams, and clears ASYS or AFE IRQ bits.
- Runtime suspend disables main clocks, switches regmap to cache-only mode, marks it dirty, and disables register-read/write clocks; resume reverses that order and syncs the cache.

## Dependencies
- Depends on MT8195 local headers for register constants, clock IDs, private data, and sub-DAI declarations: `mt8195-afe-common.h`, `mt8195-afe-clk.h`, and `mt8195-reg.h`.
- Calls MT8195 clock helpers such as `mt8195_afe_init_clock()`, `mt8195_afe_enable_main_clock()`, and paired-clock prepare/enable helpers.
- Integrates with common MediaTek AFE helpers from `../common/mtk-afe-platform-driver.h` and `../common/mtk-afe-fe-dai.h`.
- Uses kernel frameworks for DMA masks, reserved memory, reset control, regmap, runtime PM, platform IRQs, and ASoC component registration.

## Integration Points
- Binds to device tree compatible `mediatek,mt8195-audio`.
- Exposes the `AFE_PCM_NAME` platform component consumed by machine drivers and other DAI code.
- Publishes FE DAI names and stream names referenced by the MT8195 machine driver DAI links.
- Calls `mt8195_dai_adda_register()`, `mt8195_dai_etdm_register()`, and `mt8195_dai_pcm_register()`, making this file the registration root for the listed DAI source files.
- Looks up `mediatek,topckgen` for MTKAIF calibration support used by the machine driver and ADDA path.

## Risks
- MEMIF, IRQ, and clock-ID arrays are index-sensitive; enum drift in private headers can silently bind streams to wrong registers or IRQs.
- IRQ error handling clears broad hard-coded bit masks, which is defensive but can hide status-read failures or clear unrelated pending interrupts.
- Paired DL8/DL10 clock sequencing has explicit ordering and a `udelay(1)`; changing the order can affect shared-memory/agent behavior.
- Channel-merge programming assumes UL9, UL2, and UL10 are the only merged capture paths and writes channel count as `channels - 1`.
- Runtime PM uses regcache cache-only transitions; volatile-register coverage must stay accurate or resume can restore stale values.
- Probe relies on the register-read/write clock being enabled before regmap default capture and then intentionally switches to cache-only after initial suspend.

## Test/Build Signals
- Build coverage should include this platform driver with its sub-DAI objects, because it directly references `mt8195_dai_adda_register()`, `mt8195_dai_etdm_register()`, and `mt8195_dai_pcm_register()`.
- Runtime probe success requires reserved-memory assignment, 33-bit DMA mask support, MMIO mapping, clock initialization, reset control named `audiosys`, one platform IRQ, and successful ASoC component registration.
- PCM open tests should validate buffer alignment, DL7 period-size limits, constant IRQ period callbacks, and paired DL8/DL10 clock behavior.
- Suspend/resume testing should verify regcache sync, main clock toggling, and no register access while the register-read/write clock is disabled.
