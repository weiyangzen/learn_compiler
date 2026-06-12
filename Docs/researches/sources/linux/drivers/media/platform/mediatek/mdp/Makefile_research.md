# Research: sources/linux/drivers/media/platform/mediatek/mdp/Makefile

## Purpose
Defines the object composition for the legacy MediaTek MDP module.

## Important APIs/Data Structures
Builds `mtk-mdp-y` from core, component, mem2mem, register/VPU marshalling, and VPU IPC objects.

## Control Flow
No runtime flow exists. Kbuild links these objects into `mtk-mdp.o` when `CONFIG_VIDEO_MEDIATEK_MDP` is enabled.

## Dependencies
Adds `drivers/media/platform/mediatek/vpu` to include search paths for the VPU API.

## Integration Points
Matches the Kconfig module name and binds all MDP source files in this work item into one module.

## Risks
Missing an object silently removes feature paths at link time; stale include flags break VPU header resolution.

## Test/Build Signals
`make M=drivers/media/platform/mediatek/mdp` or a kernel build with the config enabled should compile and link `mtk-mdp.o`.
