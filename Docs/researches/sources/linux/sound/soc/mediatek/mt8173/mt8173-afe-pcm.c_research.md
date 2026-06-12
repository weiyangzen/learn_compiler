# Research: sources/linux/sound/soc/mediatek/mt8173/mt8173-afe-pcm.c

## Purpose
This file is the MT8173 ALSA SoC AFE platform driver. It exposes the memory interfaces used by PCM front ends, the I2S and HDMI back-end DAIs, the AFE register map, interrupt handling, runtime power management, and component registration for the MT8173 audio hardware.

## Important APIs and data structures
The main private state is `struct mt8173_afe_private`, which stores the MT8173 audio clocks indexed by `MT8173_CLK_*`. `mt8173_afe_hardware` defines PCM buffer and period limits. `mt8173_afe_pcm_dais` exposes `DL1`, `VUL`, and `I2S`; `mt8173_afe_hdmi_dais` exposes `HDMI` and `HDMIO`. `memif_data` describes the AFE memory interface registers, format fields, mono fields, enable bits, and MSB controls. `irq_data` maps AFE IRQ counters, enable bits, sample-rate fields, and clear bits. `mt8173_afe_pcm_dai_component` and `mt8173_afe_hdmi_dai_component` provide separate DAPM routing/component surfaces.

## Control flow
Probe sets a 33-bit DMA mask, allocates `mtk_base_afe` and platform-private state, optionally attaches reserved memory, maps the MMIO resource, initializes a non-cached regmap, resolves clocks, allocates memif and IRQ arrays, and assigns a fixed memif-to-IRQ mapping. It enables runtime PM, registers the common PCM platform component, creates and adds one PCM DAI component and one HDMI DAI component, then requests the AFE IRQ.

I2S startup clears 22M/24M clock power-down bits, prepare sets I2S MCLKs to `rate * 256`, programs I2S input/output registers, and enables both I2S directions. HDMI startup enables I2S3 M/B clocks; prepare computes MCLK/BCLK rates, programs TDM word/channel layout, and sets HDMI channel count; trigger enables or disables HDMI output, TDM, SPDIF/HDMI clocks, and channel interconnects.

## Dependencies
The driver depends on the common MediaTek AFE helpers in `../common/mtk-base-afe.h`, `mtk-afe-platform-driver.h`, and `mtk-afe-fe-dai.h`, plus MT8173 IDs from `mt8173-afe-common.h`. It uses Linux regmap, runtime PM, reserved memory, DMA mask handling, clock APIs, platform IRQ APIs, and ASoC component/DAI registration.

## Integration points
Machine drivers refer to CPU DAIs named `DL1`, `VUL`, `I2S`, `HDMI`, and `HDMIO`. Device tree must provide compatible `mediatek,mt8173-afe-pcm`, MMIO, IRQ, and the named clocks in `aud_clks`. Runtime PM callbacks are also stored in `mtk_base_afe` for common suspend/resume helpers.

## Risks
The fixed initialization loop assumes `afe->irqs_size` and `afe->memif_size` align enough to assign `afe->memif[i]` while iterating IRQs. Clock enable error paths are manually staged, so label ordering matters. HDMI format handling is limited to the listed channel cases and uses hard-coded TDM/HDMI mapping. Device-tree clock-name drift will fail probe early.

## Test and build signals
Build coverage comes from compiling the MT8173 ASoC platform driver and checking that all `MT8173_*` enum indexes match the common header. Runtime smoke signals are successful probe log `MT8173 AFE driver initialized.`, PCM open on `DL1`/`VUL`, HDMI playback start/stop without IRQ errors, and period interrupts reaching `snd_pcm_period_elapsed()`.
