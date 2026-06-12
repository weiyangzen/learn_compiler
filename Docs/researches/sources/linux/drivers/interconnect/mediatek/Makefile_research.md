# Research: sources/linux/drivers/interconnect/mediatek/Makefile

## Purpose
This Makefile maps MediaTek interconnect Kconfig symbols to the common EMI implementation and SoC descriptor objects.

## Important APIs/Data Structures
It adds `icc-emi.o` for `CONFIG_INTERCONNECT_MTK_DVFSRC_EMI`, `mt8183.o` for `CONFIG_INTERCONNECT_MTK_MT8183`, `mt8195.o` for `CONFIG_INTERCONNECT_MTK_MT8195`, and `mt8196.o` through a rule currently keyed to `CONFIG_INTERCONNECT_MTK_MT8195`.

## Control Flow
The kernel build includes object files according to enabled config symbols. SoC objects contain platform drivers that call the common `mtk_emi_icc_probe()` and `mtk_emi_icc_remove()`.

## Dependencies
The rules depend on matching symbols from `mediatek/Kconfig` and the source files in the same directory.

## Integration Points
Built SoC modules provide OF match tables for specific EMI compatibles. The common object exports the probe/remove functions used by those modules.

## Risks
The `mt8196.o` rule appears to use `CONFIG_INTERCONNECT_MTK_MT8195` instead of `CONFIG_INTERCONNECT_MTK_MT8196`, which would build MT8196 with MT8195 enabled and omit it when only MT8196 is selected. This report records the risk but does not change the checklist or source.

## Test/Build Signals
Build matrix testing should verify all three SoC symbols independently. A config with only `INTERCONNECT_MTK_MT8196=m/y` is the key signal for the suspected Makefile issue.
