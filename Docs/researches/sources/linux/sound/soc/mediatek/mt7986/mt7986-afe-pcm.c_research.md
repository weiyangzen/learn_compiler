# Research: sources/linux/sound/soc/mediatek/mt7986/mt7986-afe-pcm.c

## Purpose
This file is the MT7986 AFE platform driver. It provides rate transforms, FE memif DAIs, DAPM routes, memif/IRQ metadata, volatile regmap setup, bulk clock management, IRQ handling, runtime PM, sub-DAI composition, and platform-driver registration.

## Important APIs/Data Structures
- Local rate enum maps ALSA rates to MT7986 AFE FS codes.
- Clock enum and `aud_clks[]` define five bulk clocks.
- `mt7986_afe_rate_transform()` converts sample rates to hardware codes.
- `mt7986_afe_hardware` defines shared PCM hardware limits.
- `mt7986_memif_dai_driver[]` registers `DL1` playback and `UL1` capture FEs.
- `mt7986_memif_widgets[]` and routes connect DL/UL memifs to eTDM interconnect nodes.
- `memif_data[]` includes 64-bit address MSB registers and control fields for DL0 and VUL0.
- `irq_data[]` defines three MCU IRQ channels.
- `mt7986_afe_regmap_config` marks current/status registers volatile and sets raw defaults count.
- `dai_register_cbs[]` registers eTDM and memif sub-DAIs.

## Control Flow
Probe allocates AFE state, maps MMIO, initializes clocks, enables pm_runtime, temporarily enables clocks with register control bypassed to initialize regmap defaults, allocates/fills memif and IRQ arrays, requests IRQ, registers sub-DAIs, combines them, installs common AFE callbacks, and registers platform/component drivers. Runtime resume enables bulk clocks and, unless bypassed, powers audio clocks through `AUDIO_TOP_CON4` and `AUDIO_ENGEN_CON0`. Runtime suspend disables those register-controlled clocks, clears IRQ status, and disables bulk clocks. The IRQ handler masks status by MCU enable bits, notifies active memifs with valid IRQ assignments, and clears handled bits.

## Dependencies
The file depends on MT7986 register definitions, common MediaTek AFE platform/FE helpers, eTDM registration, Linux bulk clock APIs, MMIO regmap, pm_runtime, IRQ handling, and ALSA SoC DAPM APIs. DT must provide compatible `mediatek,mt7986-afe`, an MMIO resource, IRQ, and all named clocks.

## Integration Points
The WM8960 machine driver uses `DL1`, `UL1`, and `ETDM` DAI names from this platform. Common AFE code uses the memif/IRQ/rate/runtime callbacks installed here. eTDM routes connect `I032/I033` and `I150/I151` nodes to the memif widgets.

## Risks
- `pm_runtime_get_sync()` return value during regmap initialization is not checked.
- `mt7986_afe_irq_handler()` returns `IRQ_NONE` if no MCU-enabled status bits are set, then clears `status_mcu` which is zero; stale non-MCU status bits remain by design.
- Bulk clocks are enabled in both runtime PM and eTDM startup, so correct balancing depends on the clock framework's prepare/enable reference counts.
- Probe remove manually calls `pm_runtime_disable()` despite using `devm_pm_runtime_enable()` in probe.

## Test/Build Signals
Build with `CONFIG_SND_SOC_MT7986` verifies sub-DAI linkage and regmap macros. Runtime validation should cover DL1/UL1 streams, eTDM backend streams, IRQ period callbacks, suspend/resume, and regcache behavior after power transitions.
