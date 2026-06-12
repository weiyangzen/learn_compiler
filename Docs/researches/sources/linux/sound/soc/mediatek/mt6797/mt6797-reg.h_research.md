# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-reg.h

## Purpose
This header defines the MT6797 AFE register map and bit-field macros used by the platform, ADDA, memif, IRQ, interconnect, and PCM DAI drivers.

## Important APIs/Data Structures
- Register offset macros cover top audio control, AFE DAC/memif controls, DL/UL/AWB/DAI buffer addresses, ADDA source controls, IRQ MCU registers, interconnect `AFE_CONN*`, PCM interface registers, and monitor/status registers.
- Field macros define shift/mask pairs for memif sample rate, mono, enable, HD mode, IRQ count/rate/enable/clear, ADDA up/downlink controls, and PCM interface options.
- `AFE_MAX_REGISTER` bounds the regmap in `mt6797-afe-pcm.c`.

## Control Flow
No code runs here. Other MT6797 files use the constants in `regmap_write()` and `regmap_update_bits()` calls and in static metadata tables.

## Dependencies
The definitions depend on the MT6797 hardware register layout. Users include this header alongside interconnection IDs and common AFE data structures.

## Integration Points
`mt6797-afe-pcm.c` uses this header for memif/IRQ tables and runtime PM. `mt6797-dai-adda.c` uses it for ADDA source programming. `mt6797-dai-pcm.c` uses it for modem PCM register programming. DAPM controls use its `AFE_CONN*` offsets.

## Risks
- The file is large and manually generated-looking; incorrect shift/mask pairs can compile but corrupt unrelated register bits.
- Many masks are raw constants instead of typed `GENMASK`/`BIT`, which makes review harder.
- Any mismatch with `AFE_MAX_REGISTER` can cause regmap to reject valid accesses or permit unintended addresses.

## Test/Build Signals
Build confirms macro availability but not correctness. Hardware tests should cover every memif, IRQ, ADDA playback/capture, PCM1/PCM2, and DAPM interconnect path that writes these registers.
