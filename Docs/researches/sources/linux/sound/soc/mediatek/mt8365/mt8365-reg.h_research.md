# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-reg.h

## Purpose
This header centralizes MT8365 audio front-end register offsets, bit fields, masks, and small helper macros used by the MT8365 ASoC drivers. It is the register contract for memory interfaces, I2S, PCM, ADDA, DMIC, ASRC, IRQs, top clock gates, connection matrices, and related audio blocks.

## Important APIs and Data Structures
The file does not define runtime functions or structures; its API is preprocessor definitions. Important groups include base offsets such as `AFE_DAC_CON0`, `AFE_I2S_CON*`, `AFE_CONN*`, `AFE_DL*_BASE/CUR/END`, `AFE_AWB_*`, `AFE_VUL_*`, `AFE_IRQ_MCU_*`, `PCM_INTF_CON1`, `AFE_ASRC_2CH_CON*`, and `AFE_DMIC*_UL_SRC_*`.

Important bitfield groups include `AFE_I2S_CON_*`, `PCM_INTF_CON1_*`, ASRC fields such as `ASM_ON`, `IIR_EN`, `IIR_STAGE_MASK`, `O16BIT`, and `IS_MONO`, connection matrix 24-bit flags, ADDA/DMIC controls, IRQ masks, memory-interface controls, and top clock-gate masks. Helper macros such as `AutoRstThHi()`, `AutoRstThLo()`, and frequency-palette helpers are consumed by ASRC and DAI setup code.

## Control Flow
There is no direct control flow. The header is evaluated at compile time and supplies constants to source files that use regmap updates, field preparation/extraction, and register writes. Driver control flow depends on these definitions being correct for the SoC register map.

## Dependencies
The header depends on Linux bitfield and bit macro conventions indirectly through consumers using `BIT()`, `GENMASK()`, and `FIELD_PREP()`. It is included by MT8365 AFE source files through local headers and source files in the same driver directory.

## Integration Points
Every MT8365 audio DAI and PCM component that touches hardware registers integrates through this header. For this work item, `mt8365-dai-i2s.c` uses I2S, ADDA, ASRC, and connection macros, while `mt8365-dai-pcm.c` uses PCM interface fields. Other MT8365 files outside this work item likely use the memory-interface, IRQ, ADDA, and DMIC definitions.

## Risks
Register headers are high-blast-radius: a wrong offset or mask can silently program the wrong hardware block. Some macros encode SoC-specific timing formulas and palette constants, so changes require datasheet-level validation. Because many consumers use broad masks such as `0xffffffff`, field definitions must remain aligned with hardware semantics and reserved-bit expectations.

## Test and Build Signals
Build signals are all MT8365 ASoC files compiling after including this header. Runtime signals include successful register access without bus faults, expected clock/DAI/ASRC behavior, working IRQ periods, stable memory-interface pointers, and no regressions in I2S, PCM, ADDA, DMIC, or memory-interface paths after any definition change.
