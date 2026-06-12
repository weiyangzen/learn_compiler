# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-reg.h

## Purpose
This header is the MT8186 AFE register and bit-field catalog. It provides symbolic shifts, masks, helper macros, register offsets, maximum register bounds, and IRQ constants used by MT8186 audio platform, DAI, clock, and machine-support code.

## Important APIs/Data Structures
- `enum MT8186_MEMIF_PBUF_SIZE_*` defines memif pre-buffer size options.
- Register field macros follow `_SFT`, `_MASK`, and `_MASK_SFT` naming for top control, DAC, I2S, CONNSYS I2S, ASRC, gain, PCM, ADDA, sine generator, memif, IRQ, general ASRC, and ETDM blocks.
- ETDM helpers such as `ETDM_IN_CON2_MULTI_IP_CH(x)`, `ETDM_IN_CON3_FS(x)`, `ETDM_IN_CON4_FS(x)`, and `ETDM_IN_CON8_FS(x)` encode variable fields.
- Register offset macros map AFE register names such as `AFE_I2S_CON*`, `AFE_GAIN*_CON*`, `PCM_INTF_CON1`, `AFE_GENERAL*_ASRC_2CH_CON*`, `GENERAL_ASRC_MODE`, `GENERAL_ASRC_EN_ON`, and `ETDM_IN1_CON*` to offsets.
- `AFE_MAX_REGISTER`, `AFE_IRQ_STATUS_BITS`, `AFE_IRQ_CNT_SHIFT`, and `AFE_IRQ_CNT_MASK` define global regmap/IRQ limits.

## Control Flow
The header has no executable control flow. Included C files use these definitions with `regmap_write()` and `regmap_update_bits()` to encode hardware programming sequences.

## Dependencies
The macros rely on kernel bit helpers such as `BIT()` and `GENMASK()` being available before use through surrounding include order. The file itself only provides an include guard and definitions.

## Integration Points
The listed DAI files use this header indirectly through MT8186 common headers. `mt8186-dai-i2s.c` consumes I2S, CONNSYS I2S, and ASRC fields. `mt8186-dai-hw-gain.c` consumes gain fields. `mt8186-dai-pcm.c` consumes PCM fields. `mt8186-dai-src.c` consumes general ASRC fields. `mt8186-dai-tdm.c` consumes ETDM fields. `mt8186-misc-control.c` consumes sine-generator fields.

## Risks
This file is hardware-contract data: wrong offsets or bit masks can silently corrupt unrelated audio registers. Several field names are reused across different register blocks, so include users must pair each macro with the correct register. Some masks are raw constants while others are shifted masks, making misuse of `_MASK` versus `_MASK_SFT` a likely integration hazard.

## Test/Build Signals
Build signals include successful macro resolution and no duplicate/undefined field errors. Runtime signals are indirect: regmap accesses remain within `AFE_MAX_REGISTER`, DAIs program expected registers, IRQ code uses valid masks/count fields, and audio paths work across I2S, PCM, SRC, gain, sine-generator, and TDM blocks.
