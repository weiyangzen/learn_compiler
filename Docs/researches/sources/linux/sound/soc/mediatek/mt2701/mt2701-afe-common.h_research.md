# Research: sources/linux/sound/soc/mediatek/mt2701/mt2701-afe-common.h

## Purpose
This header defines MT2701-specific IDs, clock-domain constants, I2S path metadata, SoC variant flags, and the private platform state shared by MT2701 AFE source files.

## Important APIs/Data Structures
- `MT2701_PLL_DOMAIN_0_RATE` and `MT2701_PLL_DOMAIN_1_RATE` define the two MCLK parent domains.
- The first enum assigns memif IDs, I2S BE DAI IDs, and the MRG BT I/O ID.
- The IRQ enum names three ASYS interrupts.
- `enum audio_base_clock` indexes the base clock array used by clock control.
- `struct mt2701_i2s_data` stores control register and ASRC FS field metadata.
- `struct mt2701_i2s_path` tracks MCLK rate, per-direction enable/occupancy counters, I2S register metadata, and related clocks.
- `struct mt2701_soc_variants` records `has_one_heart_mode` and `i2s_num`.
- `struct mt2701_afe_private` owns I2S paths, base clocks, optional MRG clock state, and variant data.

## Control Flow
The header has no executable flow. It provides the state objects that probe code allocates, clock init fills, and DAI operations mutate during startup, prepare, trigger, and shutdown.

## Dependencies
It includes ALSA SoC, Linux clock, regmap, `mt2701-reg.h`, and the common `mtk-base-afe.h` definitions. It depends on `MTK_STREAM_NUM` from the common AFE layer.

## Integration Points
The PCM platform, clock-control implementation, and machine drivers include this header. It is the primary contract between MT2701 hardware IDs and generic MediaTek AFE helpers.

## Risks
Enum order is significant because IDs index `afe->memif`, `afe->irqs`, DAI driver IDs, and register metadata arrays. `i2s_num` must match allocated `i2s_path` entries and available clocks.

## Test/Build Signals
Successful compilation of all MT2701 files validates the shared type contract. Runtime validation appears through correct DAI registration, clock lookup, and I2S stream behavior across SoC variants.
