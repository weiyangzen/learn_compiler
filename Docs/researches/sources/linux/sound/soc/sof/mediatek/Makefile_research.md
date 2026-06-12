# Research: sources/linux/sound/soc/sof/mediatek/Makefile

## Purpose
Connects MediaTek SOF Kconfig symbols to object compilation.

## Important APIs/Data Structures
Builds `mtk-adsp-common.o` for `CONFIG_SND_SOC_SOF_MTK_COMMON` and descends into `mt8195/` or `mt8186/` for their SoC options.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` line and includes only the selected common object and subdirectories.

## Dependencies
Depends directly on the symbols declared in the adjacent Kconfig file and on subdirectory Makefiles that define SoC composite modules.

## Integration Points
The common object exports helper symbols imported by MT8186 and MT8195 modules through `MODULE_IMPORT_NS("SND_SOC_SOF_MTK_COMMON")`.

## Risks
If a SoC module uses common helpers without selecting `SND_SOC_SOF_MTK_COMMON`, link failures result. Adding another platform requires both Kconfig and Makefile updates.

## Test/Build Signals
Kbuild signals are presence of `mtk-adsp-common.o` in selected builds and correct recursive compilation of `mt8186/` or `mt8195/`.
