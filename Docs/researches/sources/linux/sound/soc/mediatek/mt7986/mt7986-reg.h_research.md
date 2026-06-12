# Research: sources/linux/sound/soc/mediatek/mt7986/mt7986-reg.h

## Purpose
This header defines MT7986 AFE register offsets and bit-field macros for audio top control, engine control, IRQs, eTDM IN/OUT, interconnect registers, memif buffer registers, and DL/VUL control fields.

## Important APIs/Data Structures
- Register offsets cover `AUDIO_TOP_CON2/4`, `AUDIO_ENGEN_CON0`, IRQ MCU registers, ETDM_IN5/OUT5 registers, AFE connection registers, memif monitor registers, DL0 buffer/control registers, and VUL0 buffer/control registers.
- `AFE_MAX_REGISTER` bounds the regmap.
- IRQ macros define status bits, counter fields, mode fields, enable fields, and clear bits.
- DL0/VUL0 macros define enable, mode, mono, HD, alignment, pbuf, and min-length fields.
- eTDM macros define clock source, sample-rate, relatch, inversion, bit length, word length, format, channel count, sync, enable, and clock divider fields.

## Control Flow
There is no executable control flow. Platform and eTDM code use these macros in regmap metadata, static memif/IRQ tables, and stream-time register updates.

## Dependencies
The header uses `BIT()` and `GENMASK()`, so includers must include bitops-style headers before or through this header's consumers. Correctness depends on MT7986 hardware register documentation.

## Integration Points
`mt7986-afe-pcm.c` uses this header for memif, IRQ, top clock, regmap, and volatile-register handling. `mt7986-dai-etdm.c` uses it to program ETDM registers. DAPM mixer controls use the AFE connection offsets.

## Risks
- Register fields are a mix of shift/mask and helper macros; callers must choose the correct raw mask or shifted mask variant.
- `AFE_MAX_REGISTER` equals `AFE_VUL0_CON0`; future valid registers above it would be inaccessible through regmap until updated.
- eTDM inversion macros exist but the current eTDM DAI code does not apply parsed inversion flags.

## Test/Build Signals
Compilation validates macro availability. Hardware validation should include memif DMA address programming, IRQ generation/clear, ETDM clock/sample-rate setup, and DAPM interconnect switch operation.
