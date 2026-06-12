# Research: sources/linux/sound/soc/mediatek/common/Makefile

## Purpose

This Makefile builds the MediaTek common ASoC helper module and the optional Bluetooth SCO CVSD/MSBC driver.

## Important APIs and Data Structures

- `snd-soc-mtk-common-y` includes `mtk-afe-platform-driver.o`, `mtk-afe-fe-dai.o`, `mtk-dsp-sof-common.o`, `mtk-soundcard-driver.o`, and `mtk-dai-adda-common.o`.
- `obj-$(CONFIG_SND_SOC_MEDIATEK)` builds `snd-soc-mtk-common.o`.
- `obj-$(CONFIG_SND_SOC_MTK_BTCVSD)` builds `mtk-btcvsd.o`.

## Control Flow

Kbuild links the shared helper objects into one common object when MediaTek ASoC support is enabled, and builds BTCVSD independently when selected.

## Dependencies

The common object depends on shared headers and exported symbols used by MediaTek SoC drivers. BTCVSD depends on its own Kconfig option.

## Integration Points

The common object exports AFE FE/platform, ADDA rate, SOF, and sound-card helper APIs used by SoC-specific drivers.

## Risks

Adding a new common helper without updating this Makefile would cause missing symbol errors in SoC directories. BTCVSD is not part of the common object and must be selected separately.

## Test and Build Signals

Builds with `CONFIG_SND_SOC_MEDIATEK` should produce `snd-soc-mtk-common.o`; builds with `CONFIG_SND_SOC_MTK_BTCVSD` should compile `mtk-btcvsd.o`.
