# Research: sources/linux/sound/soc/mediatek/Kconfig

## Purpose

This Kconfig file declares MediaTek ASoC common support plus platform and machine-driver options for multiple MT27xx, MT67xx, MT79xx, MT81xx, and MT83xx SoCs.

## Important APIs and Data Structures

- `SND_SOC_MEDIATEK` is the common tristate and selects `REGMAP_MMIO`.
- SoC platform options include MT2701, MT6797, MT7986, MT8173, MT8183, MT8186, MT8188, MT8189, MT8192, MT8195, and MT8365.
- Machine options select required codecs such as MT635x PMIC codecs, RT/NAU/MAX/ES/CS/AW codecs, BT SCO, DMIC, HDMI codec, and jack-detect dependencies.
- `SND_SOC_MTK_BTCVSD` enables the Bluetooth SCO CVSD/MSBC driver.

## Control Flow

Kconfig exposes a large `Mediatek` menu where SoC platform drivers select the common layer and board drivers depend on the relevant SoC plus bus/GPIO/PMIC dependencies.

## Dependencies

Dependencies vary by SoC and board, commonly `ARCH_MEDIATEK`, `COMPILE_TEST`, `COMMON_CLK`, `I2C`, `GPIOLIB`, `MTK_PMIC_WRAP`, and codec-specific symbols.

## Integration Points

The symbols drive the MediaTek Makefile to enter common and SoC-specific subdirectories and to compile machine drivers with the codec support they need.

## Risks

Many board options select multiple codecs, so dependency drift can cause build failures. New SoC drivers should select `SND_SOC_MEDIATEK` to get the common helpers. Optional PMIC/ACCDET relationships are represented with nuanced dependencies.

## Test and Build Signals

Menuconfig dependency resolution, allmodconfig/allyesconfig compile coverage, and successful creation of common plus selected SoC/machine objects are the main build signals.
