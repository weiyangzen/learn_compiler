# Research: sources/linux/drivers/media/platform/mediatek/mdp3/Makefile

## Purpose
Defines the object composition for the MDP3 driver module.

## Important APIs/Data Structures
`mtk-mdp3-y` aggregates `mdp_cfg_data.o`, `mtk-mdp3-core.o`, `mtk-mdp3-vpu.o`, `mtk-mdp3-regs.o`, `mtk-mdp3-m2m.o`, `mtk-mdp3-comp.o`, and `mtk-mdp3-cmdq.o`. `obj-$(CONFIG_VIDEO_MEDIATEK_MDP3)` emits `mtk-mdp3.o`.

## Control Flow
No runtime flow exists. Kbuild links configuration data, core lifecycle, VPU/SCP integration, register helpers, mem2mem handling, component operations, and CMDQ submission into one module.

## Dependencies
Driven by `VIDEO_MEDIATEK_MDP3` from Kconfig and standard kernel media/platform build infrastructure.

## Integration Points
Connects the listed MDP3 implementation files into the kernel build.

## Risks
Adding a new implementation file or splitting a subsystem requires updating this object list. Missing objects can fail at link time or remove runtime paths.

## Test/Build Signals
`make M=drivers/media/platform/mediatek/mdp3` or full kernel builds with `CONFIG_VIDEO_MEDIATEK_MDP3` validate the Makefile.
