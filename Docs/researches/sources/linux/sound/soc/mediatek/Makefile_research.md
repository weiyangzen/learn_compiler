# Research: sources/linux/sound/soc/mediatek/Makefile

## Purpose

This Makefile dispatches MediaTek ASoC builds into the common helper directory and each enabled SoC-specific directory.

## Important APIs and Data Structures

- `obj-$(CONFIG_SND_SOC_MEDIATEK) += common/` includes shared code.
- SoC config symbols add subdirectories such as `mt2701/`, `mt6797/`, `mt7986/`, `mt8173/`, `mt8183/`, `mt8186/`, `mt8188/`, `mt8192/`, `mt8195/`, `mt8365/`, and `mt8189/`.

## Control Flow

Kbuild descends into selected subdirectories according to enabled config symbols.

## Dependencies

It depends on MediaTek Kconfig symbols and the presence of each subdirectory's own Makefile.

## Integration Points

This is the build entry point tying the common AFE/sound-card helpers to SoC-specific platform and machine drivers.

## Risks

Missing a new SoC subdirectory entry would make its Kconfig option ineffective. Building a SoC directory without common support would break shared symbol references, so SoC options must select `SND_SOC_MEDIATEK`.

## Test and Build Signals

Selected configs should show Kbuild descending into `common/` and the corresponding SoC directories.
