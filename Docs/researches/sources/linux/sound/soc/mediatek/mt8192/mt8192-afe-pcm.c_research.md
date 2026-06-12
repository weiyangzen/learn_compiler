# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-pcm.c

## Purpose

This is the MT8192 AFE platform driver. It defines front-end memory-interface DAIs, DAPM routing for memif capture/playback paths, memif register metadata, IRQ metadata, regmap caching behavior, runtime PM, interrupt handling, and platform probe/remove.

## Important APIs/Data Structures

`mt8192_afe_hardware` describes common PCM buffer constraints and formats. `mt8192_memif_dai_driver[]` declares FE DAIs such as `DL1`, `DL12`, `DL2` through `DL9`, `UL1` through `UL8`, mono DAI capture paths, and HDMI playback. `mt8192_memif_widgets[]` and `mt8192_memif_routes[]` describe DAPM routing and tiny connection widgets.

`memif_data[MT8192_MEMIF_NUM]` maps each memif ID to base/current/end registers, MSB registers, sample-rate fields, mono/quad-channel fields, enable bits, high-definition mode fields, pbuf settings, and minimum-length fields. `irq_data[MT8192_IRQ_NUM]` maps each IRQ to count, sample-rate, enable, and clear registers. `memif_irq_usage[]` assigns a fixed IRQ to each memif.

The platform driver entry points are `mt8192_afe_pcm_dev_probe()`, `mt8192_afe_pcm_dev_remove()`, runtime suspend/resume callbacks, and `mt8192_afe_irq_handler()`.

## Control Flow

Probe sets a 34-bit DMA mask, allocates `mtk_base_afe` and `mt8192_afe_private`, initializes reserved memory behavior, clocks, reset control, runtime PM, and the regmap cache. It allocates memif and IRQ arrays, attaches table entries, requests the hardware IRQ, initializes `afe->sub_dais`, invokes the DAI registration callbacks for ADDA, I2S, PCM, TDM, and memif, combines sub-DAIs, installs platform hooks, and registers the ASoC component.

Runtime resume enables clocks, syncs regcache, enables power-saving DCM, configures 32-bit CPU write alignment and 24-bit interconnect output, then enables AFE. Runtime suspend disables AFE, waits for retention-off indication, clears IRQ status, resets sinegen state, switches the regmap cache to cache-only, and disables clocks.

The IRQ handler reads MCU-enabled IRQ status, calls `snd_pcm_period_elapsed()` for active memifs whose assigned IRQ bit is set, then clears the status bits.

## Dependencies

This file depends on the common MediaTek AFE platform helpers, Linux DMA, reset, PM runtime, regmap, syscon, OF reserved memory, and ASoC. It depends on helper APIs from the listed MT8192 clock, GPIO, control, DAI, and interconnection files.

## Integration Points

This file is the central integration point for all listed MT8192 modules. DAI registration functions add their sub-DAIs to `afe->sub_dais`; `mtk_afe_combine_sub_dai()` then produces the final component registration. The rate transform hooks connect shared control logic to the generic MediaTek FE ops. Clock hooks connect runtime PM to `mt8192-afe-clk.c`.

## Risks

The memif and IRQ tables are large hardware contracts; wrong register offsets or shifts can corrupt unrelated paths. Probe temporarily bypasses normal runtime regmap control to populate the cache, so failures in that sequence can leave clocks or cache mode inconsistent. The remove path disables runtime PM and then may call runtime suspend and also disables clocks again, so clock balance depends on CCF tolerance and previous state. IRQ handling assumes status bits align with `irq_en_shift` values in the IRQ table.

## Test/Build Signals

Build should validate all DAI registration callbacks and register macros. Runtime signals include successful probe for compatible `mediatek,mt8192-audio`, no reset/regmap/IRQ request failures, correct ALSA DAI exposure for all memifs and back ends, period interrupts advancing PCM streams, and clean runtime suspend/resume with no regcache sync or clock errors.
