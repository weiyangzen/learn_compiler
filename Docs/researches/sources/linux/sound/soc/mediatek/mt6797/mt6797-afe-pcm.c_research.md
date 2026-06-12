# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-afe-pcm.c

## Purpose
This file is the MT6797 AFE platform driver. It provides rate transforms, memif FE DAIs, memif DAPM routes, memif/IRQ hardware metadata, regmap setup, IRQ handling, runtime PM, sub-DAI composition, and platform-driver registration.

## Important APIs/Data Structures
- Rate enums map general, DAI-memif, and PCM register FS values.
- `mt6797_general_rate_transform()` and `mt6797_rate_transform()` convert ALSA rates to hardware codes.
- `mt6797_afe_hardware` defines shared PCM constraints.
- `mt6797_memif_dai_driver[]` registers playback DL1-DL3 and capture UL/mono memif DAIs using common `mtk_afe_fe_ops`.
- `mt6797_memif_widgets[]` and `mt6797_memif_routes[]` define capture interconnect from ADDA/DL sources to UL memifs.
- `memif_data[]` maps each memif to base/current registers, FS fields, mono fields, enable bits, and HD mode bits.
- `irq_data[]` maps IRQ counter, FS, enable, and clear registers for IRQ1/2/3/4/7.
- `mt6797_afe_regmap_config` defines 32-bit MMIO regmap access up to `AFE_MAX_REGISTER`.
- `dai_register_cbs[]` composes ADDA, PCM, hostless, and memif DAIs.

## Control Flow
Probe allocates base and private AFE data, initializes clocks, maps MMIO, creates a regmap, allocates/fills memif and IRQ arrays, requests the platform IRQ, initializes `afe->sub_dais`, calls all sub-DAI registration callbacks, combines sub-DAIs into final DAI arrays, installs hardware/rate/runtime callbacks, enables pm_runtime, and registers the common PCM platform and MT6797 DAI component. Runtime resume enables clocks, configures MCU IRQ routing, normal memif alignment, 24-bit output ports, and AFE enable. Runtime suspend disables AFE, polls retention status, clears IRQs, and disables clocks. The IRQ handler masks status by MCU enable bits, calls `snd_pcm_period_elapsed()` for active memifs, then clears status bits.

## Dependencies
The file depends on MT6797 clock control, interconnection IDs, register macros, common MediaTek AFE platform and FE DAI helpers, sub-DAI registration implementations, Linux MMIO/regmap, pm_runtime, and ALSA SoC DAI/DAPM APIs. Device tree must provide the compatible string, MMIO resource, IRQ, and required clocks.

## Integration Points
Machine drivers consume the DAI names registered here and by sub-DAIs. The common AFE core uses `afe->memif`, `afe->irqs`, `memif_fs`, `irq_fs`, and runtime callbacks. Sub-DAI files append their DAI drivers/routes before `mtk_afe_combine_sub_dai()` flattens them for component registration.

## Risks
- The listed source snapshot shows an extra closing brace in `mt6797_memif_dai_driver[]` near `UL_MONO_1`; if present, it is a compile-time syntax error.
- `mt6797_afe_irq_handler()` indexes `afe->irqs[memif->irq_usage]` without checking negative `irq_usage`; active memifs must always have a valid IRQ assignment.
- Runtime PM probe error handling disables pm_runtime but does not call a matching put after `pm_runtime_get_sync()` in all failure paths.
- The clock enable helper may hide errors, causing register access with clocks not actually enabled.

## Test/Build Signals
Build with `CONFIG_SND_SOC_MT6797` is critical because table syntax and sub-DAI linkage are fragile. Runtime signals include card DAI enumeration, playback/capture on all memifs, IRQ period callbacks, runtime suspend/resume, and DAPM route toggling from ADDA to UL memifs.
