# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-reg.h

## Purpose
Defines the MT8183 audio front-end register map and bitfield constants used by the MT8183 ASoC driver code. It is a hardware contract header: register offsets, shift values, unshifted masks, and shifted masks let C code program memory interfaces, interconnect routing, ADDA, I2S/TDM/PCM paths, IRQs, sine generator, sidetone, HDMI output, and debug/monitor blocks through regmap operations.

## Important APIs/Data Structures
- Register offset macros such as `AUDIO_TOP_CON0`, `AFE_DAC_CON0`, `AFE_CONN0`, `AFE_DL1_BASE`, `AFE_VUL_BASE`, `AFE_ADDA_DL_SRC2_CON0`, `AFE_IRQ_MCU_CON*`, and `AFE_TDM_CON1`.
- Bitfield triplets follow the local convention `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT`.
- Memory-interface fields cover base/current/end registers, sample-rate modes, mono/HD alignment, AXI sign, and enable bits.
- IRQ fields cover per-IRQ mode, enable, clear, miss-clear, and counter programming.
- Interface fields cover ADDA DL/UL, MTKAIF, I2S, PCM, TDM, sidetone, sine generator, and HDMI output controls.

## Control Flow
This file has no executable control flow. Runtime behavior is produced when MT8183 driver code includes these constants and uses them in `regmap_write()` or `regmap_update_bits()` sequences. The paired shifted and unshifted masks are intended to keep callers explicit about whether a value is raw field data or already shifted into register position.

## Dependencies
- Depends only on the C preprocessor and the `_MT8183_REG_H_` include guard.
- Consumers depend on the constants matching MT8183 hardware documentation and register layout.
- The constants are designed for Linux regmap-style register access with 32-bit audio registers.

## Integration Points
- MT8183 AFE platform, DAI, clock, IRQ, and DAPM code include this header to address hardware registers.
- The names encode the contract between higher-level ALSA controls and low-level audio top/AFE blocks.
- The repeated field naming convention lets common MediaTek helper code describe memifs and IRQs in data tables.

## Risks
- Any incorrect offset or bit shift can silently route audio to the wrong interconnect port, enable the wrong interface, or leave interrupts uncleared.
- The file is large and generated-looking; manual edits risk inconsistent `_SFT`, `_MASK`, and `_MASK_SFT` triplets.
- Constants with very similar names, such as multiple `AFE_CONN*`, IRQ, and channel fields, are easy to misuse across playback/capture paths.

## Test/Build Signals
- Build signal is successful compilation of MT8183 audio drivers that include this header.
- Runtime signals include successful PCM open/start/stop, correct DAPM route activation, and absence of IRQ storms or missing period interrupts.
- Hardware validation should cover playback, capture, ADDA, I2S/TDM/PCM, and suspend/resume because this header spans all of those register domains.
