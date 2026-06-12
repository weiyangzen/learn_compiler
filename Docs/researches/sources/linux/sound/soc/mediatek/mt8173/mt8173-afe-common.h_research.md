# Research: sources/linux/sound/soc/mediatek/mt8173/mt8173-afe-common.h

## Purpose
This header defines MT8173 AFE memif IDs, backend IO IDs, IRQ IDs, and clock IDs shared by the MT8173 AFE platform and machine support.

## Important APIs/Data Structures
- The first enum lists memifs (`DL1`, `DL2`, `VUL`, `DAI`, `AWB`, `MOD_DAI`, `HDMI`) and then backend IO IDs (`MOD_PCM1`, `MOD_PCM2`, `PMIC`, `I2S`, second I2S, hardware gains, merge output/input, DAIBT, HDMI).
- The second enum lists IRQ IDs for DL1, DL2, VUL, DAI, AWB, MOD_DAI, HDMI, and `MT8173_AFE_IRQ_NUM`.
- The third enum lists clock IDs for infrastructure audio, top audio/audio-bus power-down gates, I2S master clocks, I2S3 bit clock, and BCK0/BCK1.

## Control Flow
The header has no code. Platform implementation code uses these IDs to index memif tables, IRQ tables, DAI arrays, and clock arrays.

## Dependencies
It includes Linux clock and regmap headers. The enum values must match the register/table layout in MT8173 platform code and the DAI names used by MT8173 machine drivers.

## Integration Points
This is the shared ID contract for MT8173 AFE code. The Makefile in this work item builds `mt8173-afe-pcm.o`, which is expected to include or otherwise align with this header.

## Risks
- The memif and IO IDs share one enum namespace, so insertion or reordering can break table alignment.
- Clock IDs encode expected array ordering; missing clock table updates can cause wrong clock gates to be enabled or disabled.
- This header does not define private structs or APIs, so implementation files must duplicate or separately define additional state contracts.

## Test/Build Signals
Build with `CONFIG_SND_SOC_MT8173` validates enum use across the MT8173 platform source. Runtime signals include successful memif stream operation, IRQ period handling, I2S/HDMI/DAIBT backend operation, and suspend/resume clock balance.
