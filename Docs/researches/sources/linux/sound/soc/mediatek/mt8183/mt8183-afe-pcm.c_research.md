# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-afe-pcm.c

## Purpose
This is the MT8183 AFE platform driver. It provides PCM memory-interface DAIs, rate conversion helpers, AFE regmap and IRQ handling, runtime PM, reset/cache setup, sub-DAI aggregation, and registration of the common platform and combined DAI components.

## Important APIs and data structures
`mt8183_general_rate_transform()` and `mt8183_rate_transform()` convert PCM rates into hardware register encodings, with a special MOD_DAI mapping. `mt8183_afe_hardware` defines PCM constraints. `mt8183_memif_dai_driver` exposes FE DAIs `DL1`, `DL2`, `DL3`, `UL1`, `UL2`, `UL3`, `UL4`, `UL_MONO_1`, and `HDMI`. `memif_data` and `irq_data` describe register fields for memifs and IRQs. `mt8183_is_volatile_reg()` defines the volatile register set for the flat regcache. `dai_register_cbs[]` aggregates ADDA, I2S, PCM, TDM, hostless, and memif DAI registration.

## Control flow
Probe sets a 34-bit DMA mask, allocates AFE/private state, optionally initializes reserved memory, initializes clocks, enables runtime PM, attaches a syscon regmap from the parent node, resets audiosys, temporarily powers the hardware to seed regcache defaults, then marks regcache cache-only and dirty. It allocates and initializes memif and IRQ arrays, assigns HDMI to const IRQ 8, requests the platform IRQ, initializes the sub-DAI list, runs all DAI registration callbacks, combines sub-DAIs, assigns hardware/rate/runtime callbacks, and registers both the common PCM platform component and combined MT8183 DAI component.

Runtime resume enables base clocks, syncs regcache, enables audio DCM, programs CPU high-definition alignment and 24-bit output ports, and enables AFE. Runtime suspend disables AFE, polls for off acknowledgement, clears IRQ status twice, switches regcache to cache-only, marks it dirty, and disables clocks. The IRQ handler masks hardware status with MCU-enabled IRQs, calls `snd_pcm_period_elapsed()` for active memifs whose assigned IRQ fired, and clears status.

## Dependencies
The driver depends on `mt8183-afe-common.h`, `mt8183-afe-clk.h`, `mt8183-interconnection.h`, `mt8183-reg.h`, and common MediaTek AFE platform/FE helpers. It uses syscon regmap attachment through the parent OF node, Linux reset controls, runtime PM, reserved memory, and ASoC component registration.

## Integration points
DAI implementation files register sub-DAIs into `afe->sub_dais`; this file combines them with memif DAIs. Machine drivers consume CPU DAI names exposed here and by sub-DAIs. Device tree must provide compatible `mediatek,mt8183-audio`, the parent syscon, `audiosys` reset, IRQ, clocks, and optional reserved memory.

## Risks
The memif enum order and `memif_data[]` initializer order must stay aligned; the array order is not visually identical to the enum order for VUL12/VUL2/AWB entries, so index mistakes would be high impact. Register cache behavior depends on correct volatile ranges. Probe failure after `pm_runtime_get_sync()` paths must avoid leaving clocks enabled. IRQ 8 is hard-bound to HDMI/TDM behavior.

## Test and build signals
Build signals include successful linkage of all `dai_register_cbs[]` targets from the Makefile aggregate. Runtime signals include successful `mediatek,mt8183-audio` probe, valid regcache initialization, PCM period interrupts without `IRQ_NONE` storms, working runtime suspend/resume, and exposure of all FE and BE DAI names consumed by the board drivers.
