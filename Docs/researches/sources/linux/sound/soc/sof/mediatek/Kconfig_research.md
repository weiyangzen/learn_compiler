# Research: sources/linux/sound/soc/sof/mediatek/Kconfig

## Purpose
Defines Kconfig switches for MediaTek SOF ADSP support and the MT8186/MT8195 platform drivers.

## Important APIs/Data Structures
Defines `SND_SOC_SOF_MTK_TOPLEVEL`, hidden `SND_SOC_SOF_MTK_COMMON`, `SND_SOC_SOF_MT8186`, and `SND_SOC_SOF_MT8195`.

## Control Flow
The top-level option gates all MediaTek entries. Selecting an SoC option selects the common MediaTek SOF layer, while both SoC drivers require `MTK_ADSP_IPC`.

## Dependencies
Requires ARM64 or compile-test and `SND_SOC_SOF_OF`. The common option selects OF device glue, SOF core, IPC3, Xtensa support, and compressed audio support.

## Integration Points
The Makefiles use these symbols to include `mtk-adsp-common.o`, `mt8186/`, and `mt8195/`. Platform code assumes IPC3 and Xtensa firmware support from this configuration.

## Risks
Missing `MTK_ADSP_IPC` prevents SoC drivers from building. The common option is hidden and must be reached through a platform select, so new MediaTek platforms must wire selection carefully.

## Test/Build Signals
Configuration coverage should include `CONFIG_SND_SOC_SOF_MT8186=m/y`, `CONFIG_SND_SOC_SOF_MT8195=m/y`, compile-test builds, and dependency-resolution checks for selected SOF IPC3/Xtensa symbols.
