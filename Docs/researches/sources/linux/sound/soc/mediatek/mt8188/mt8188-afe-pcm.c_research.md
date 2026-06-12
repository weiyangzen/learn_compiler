# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-afe-pcm.c

## Purpose
`mt8188-afe-pcm.c` is the MT8188 AFE platform driver and front-end memif implementation. It defines supported PCM hardware limits, sample-rate timing translation, memif DAIs, DAPM routing/control tables for memory interfaces, IRQ data, regmap behavior, runtime PM, bus protection/reset sequencing, and platform probe/registration for the `mediatek,mt8188-afe` device.

## Important APIs and Data Structures
- `mt8188_afe_hardware` defines common PCM constraints: mmap/interleaved formats, period limits, and maximum buffer size.
- `mt8188_afe_rates[]` and `mt8188_afe_fs_timing()` translate sample rates into MT8188 AFE timing values.
- `struct mtk_dai_memif_priv` caches per-memif ASYS timing and optional FS timing override from ALSA controls.
- `mt8188_afe_cm[]` describes three channel-merge units used by selected uplink memifs (`UL9`, `UL2`, `UL10`).
- `mt8188_afe_fe_dai_ops` wires startup, shutdown, hw_params, hw_free, prepare, and trigger callbacks for all memif DAIs.
- `mt8188_memif_dai_driver[]` defines playback memifs `DL2`, `DL3`, `DL6`, `DL7`, `DL8`, `DL10`, `DL11` and capture memifs `UL1`, `UL2`, `UL3`, `UL4`, `UL5`, `UL6`, `UL8`, `UL9`, `UL10`.
- `memif_data[]` maps each memif id to base/current/end address registers, FS fields, mono/odd flags, enable bits, HD bits, agent disable bits, channel fields, and MSB address fields.
- `irq_data[]` and `mt8188_afe_memif_const_irqs[]` define fixed IRQ ownership for memifs.
- `mt8188_afe_regmap_config` uses 32-bit register access, flat cache, `AFE_MAX_REGISTER`, and `mt8188_is_volatile_reg()` for hardware-changing/status registers.
- `mt8188_afe_pcm_dev_probe()` is the platform probe entry point.

## Control Flow
Probe initializes reserved memory and a 33-bit DMA mask, allocates `mtk_base_afe` plus MT8188 private state, maps AFE registers, finds infracfg, resets audiosys under bus protection, initializes clocks, allocates IRQ and memif arrays, requests the platform IRQ, registers all sub-DAIs through `dai_register_cbs`, combines them into one component, installs runtime PM callbacks, parses optional OF data, resumes the device for register-cache initialization, creates the regmap, applies clock-gate patches, registers the ASoC component, writes register defaults, then returns the device to runtime suspend/cache-only state.

During stream startup the FE path delegates to common MediaTek startup, enforces 0x40-byte buffer alignment, and adds a DL7-specific period-size maximum. `hw_params` configures channel merge and channel count before delegating to the common FE handler. Trigger start enables channel merge, enables the memif, writes IRQ period counter and FS timing, optionally delays capture to account for AXI minlen, and enables the IRQ. Trigger stop disables channel merge and memif, disables the IRQ, and clears pending IRQ status. The IRQ handler reads status and mask, filters to CPU-visible IRQs, walks memifs with assigned IRQs, calls `snd_pcm_period_elapsed()`, and clears AFE/ASYS IRQ bits.

Runtime resume calls the MediaTek SMC audio sideband operation, enables register-access clocks, restores regcache, and enables the main AFE clock unless bypassed. Runtime suspend disables main clock, marks the regcache dirty/cache-only, and disables register-access clocks.

## Dependencies
This file depends on Linux platform, DMA, reserved-memory, reset, syscon/regmap, runtime PM, IRQ, ARM SMCCC, and MediaTek infracfg APIs. It depends on ALSA SoC platform helpers from `../common/mtk-afe-platform-driver.h` and `../common/mtk-afe-fe-dai.h`, and on local clock/common/register headers. It also calls the four DAI registration functions declared in `mt8188-afe-common.h`.

## Integration Points
This is the integration hub for the listed MT8188 ASoC files. It calls `mt8188_afe_init_clock()` from the clock layer, registers ADDA/DMIC/eTDM/PCM/memif DAIs, exposes the `mtk_afe_pcm_platform` component, provides `mt8188_afe_fs_timing()` for other DAIs, and supplies `afe->memif_fs`/`afe->irq_fs` callbacks for the common memif engine. DAPM routes from ADDA, DMIC, eTDM, and PCM connect to the memif widgets and internal AFE connection widgets defined in this file.

## Risks
- Probe is long and order-sensitive: reset, bus protection, clocks, runtime PM, regmap cache, and component registration all have dependencies that can fail at different stages.
- `mt8188_memif_fs()` special-cases `DL10`, `UL8`, and `UL3` for eTDM timing; route/control mismatches can produce wrong IRQ/memif timing.
- Fixed IRQ assignment sets every memif IRQ as occupied, limiting dynamic reuse and requiring `mt8188_afe_memif_const_irqs[]` to stay aligned with `memif_data[]`.
- Capture trigger computes a microsecond delay from runtime channel/sample-bit data; invalid or unexpected runtime params would affect startup latency.
- The volatile register list is large and manual. Missing a status/current register can corrupt regcache behavior across runtime suspend/resume.

## Test and Build Signals
Build coverage requires `CONFIG_SND_SOC_MEDIATEK`, MT8188 register definitions, reset/syscon support, and the common MediaTek AFE framework. Runtime validation should cover platform probe, reset/bus-protect success, component registration, runtime PM suspend/resume with regcache sync, all memif DAIs starting/stopping, IRQ period elapsed delivery, DL7 period constraint behavior, channel-merge capture paths (`UL2`, `UL9`, `UL10`), and eTDM-linked memifs (`DL10`, `UL8`, `UL3`). Kernel logs from `dev_err_probe()`, IRQ status errors, and clock/regmap initialization failures are key diagnostic signals.
