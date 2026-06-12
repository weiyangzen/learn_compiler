# Research: sources/linux/drivers/media/platform/mediatek/vcodec/Makefile

## Purpose
Top-level build dispatcher for the MediaTek vcodec directory. It always descends into common, encoder, and decoder subdirectories when this subtree is visited by Kbuild.

## Important APIs/Data Structures
The only build directives are `obj-y += common/`, `obj-y += encoder/`, and `obj-y += decoder/`.

## Control Flow
Kbuild enters the common, encoder, and decoder directories; each subdirectory Makefile then decides which objects are actually built based on `CONFIG_VIDEO_MEDIATEK_VCODEC` and related symbols.

## Dependencies
Depends on Kbuild recursion and the subdirectory Makefiles. It has no direct source-level dependencies.

## Integration Points
Connects the Kconfig-selected MediaTek vcodec driver into the common, encoder, and decoder compilation units. The files in this work item are primarily under common and decoder.

## Risks
Because all subdirectories are listed under `obj-y`, build gating must be correct in the nested Makefiles. Removing one entry would silently drop a whole subsystem from builds.

## Test/Build Signals
A kernel build with the media platform tree enabled should visit all three subdirectories. Object inclusion is confirmed by `mtk-vcodec-common.o`, `mtk-vcodec-dec.o`, and encoder objects when the main config is enabled.
