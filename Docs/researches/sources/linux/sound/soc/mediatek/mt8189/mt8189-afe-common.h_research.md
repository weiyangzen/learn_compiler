# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-common.h

## Purpose

`mt8189-afe-common.h` defines shared MT8189 AFE constants, IDs, private driver state, and DAI registration prototypes. It is the common contract used by the MT8189 platform driver, DAI implementations, and clock code to agree on sample-rate encodings, memory interfaces, DAI IDs, IRQ IDs, clock gates, MCLK IDs, and per-SoC private data.

## Important APIs and Data Structures

- Rate enums define generic AFE rate indexes, IPM 2.0 hardware rate codes, DAI memif rate codes, and PCM rate codes.
- MTKAIF protocol IDs enumerate protocol 1, protocol 2, and protocol 2 clock phase 2.
- The main DAI/memif enum assigns IDs for downlink memifs, VUL capture memifs, ETDM input memifs, HDMI, and logical DAI blocks such as ADDA, AP DMIC, I2S input/output, PCM, TDM, and DPTX TDM.
- IRQ enums define regular AFE IRQ IDs and a custom TDM IRQ namespace.
- Audio clock-gate IDs and MCLK IDs are shared with the clock implementation.
- `struct mt8189_afe_private` stores the clock array, PMIC regmap, DAI-private pointers, MTKAIF calibration/protocol state, VS1 vote state, cached MCK rates, and channel-merge state.
- Registration prototypes expose `mt8189_dai_adda_register`, `mt8189_dai_i2s_register`, `mt8189_dai_pcm_register`, and `mt8189_dai_tdm_register`.

## Control Flow

This header does not execute code. Its IDs drive control flow in the implementation files: platform probe allocates and stores `mt8189_afe_private`, clock initialization fills `clk`, DAI registration populates entries in `dai_priv`, and stream setup uses rate, memif, IRQ, MCLK, and protocol IDs to program the correct hardware registers.

## Dependencies

The header includes Linux regmap, ALSA SoC, `mt8189-reg.h`, and the common MediaTek `mtk-base-afe.h`. It depends on the MT8189 register header for field names consumed by implementation files and on the common AFE framework for `struct mtk_base_afe` ownership and platform-private storage.

## Integration Points

All MT8189 audio implementation files use this header as their shared namespace. Clock code reads `mt8189_afe_private::clk` and MCLK IDs; DAI code uses memif/DAI IDs and `dai_priv`; ADDA code uses MTKAIF protocol and calibration fields; PMIC-related code can use `pmic_regmap`; channel-merge code uses `cm_rate` and `cm_channels`. The registration prototypes let the platform driver assemble the full AFE DAI set.

## Risks

Enum order is ABI-like inside the driver because IDs index arrays such as memif tables, DAI-private storage, clock-gate mappings, and MCK caches. Inserting or reordering values can break unrelated code unless all users are updated together. `mtkaif_chosen_phase` and `mtkaif_phase_cycle` are fixed-size arrays of four entries, so calibration code must not assume more lanes without resizing the private state. Shared booleans for ADDA/VS1 vote state need consistent updates across playback/capture paths to avoid stale PMIC votes.

## Test and Build Signals

Build signals include successful compilation of every MT8189 source that includes this header and no enum/prototype mismatches. Runtime signals include successful DAI registration for ADDA, I2S, PCM, and TDM; correct memif and IRQ selection during playback/capture; stable MTKAIF calibration state; correct MCLK cache behavior; and no out-of-bounds array access warnings from sanitizers or debug builds when DAI, IRQ, or MCK IDs are used.
