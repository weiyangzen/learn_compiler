# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-afe-common.h

## Purpose
This header defines shared MT6797 AFE IDs, private state, rate-transform APIs, and DAI registration hooks.

## Important APIs/Data Structures
- The main enum assigns memif IDs (`DL1`, `DL2`, `DL3`, `VUL`, `AWB`, `VUL12`, `DAI`, `MOD_DAI`) followed by BE/virtual DAI IDs (`ADDA`, `PCM_1`, `PCM_2`, hostless loopback/speech).
- The IRQ enum names IRQ 1, 2, 3, 4, and 7.
- `struct mt6797_afe_private` stores the resolved clock pointer array.
- `mt6797_general_rate_transform()` and `mt6797_rate_transform()` convert sample rates to register FS values.
- `mt6797_dai_adda_register()`, `mt6797_dai_pcm_register()`, and `mt6797_dai_hostless_register()` add sub-DAIs to the common AFE list.

## Control Flow
The platform probe initializes `mt6797_afe_private`, then calls each DAI registration function through callbacks. Runtime stream setup calls the rate-transform functions through memif/IRQ callbacks and DAI `hw_params`.

## Dependencies
It includes ALSA SoC, Linux list and regmap APIs, and `../common/mtk-base-afe.h`. It forward-declares `struct clk`.

## Integration Points
All MT6797 implementation files include this header. It is the contract among the core PCM platform driver, clock code, ADDA DAI, PCM DAI, hostless DAI, and MT6351 machine driver.

## Risks
Enum values are used as DAI IDs and array indexes. Changing order or inserting values without adjusting metadata arrays would misroute memifs, IRQs, and DAIs.

## Test/Build Signals
Build success across all MT6797 objects validates the shared declarations. Runtime signals include successful sub-DAI combination and correct rate programming for memif, ADDA, and PCM paths.
