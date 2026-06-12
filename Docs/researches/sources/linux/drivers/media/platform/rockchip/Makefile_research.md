# Research: sources/linux/drivers/media/platform/rockchip/Makefile

## Purpose
This Makefile descends into Rockchip media driver subdirectories so their own Makefiles can add objects based on selected Kconfig symbols.

## Important APIs/Data Structures
The file adds `rga/`, `rkcif/`, `rkisp1/`, and `rkvdec/` to `obj-y`. This is a directory traversal Makefile rather than a direct object list.

## Control Flow
At build time, kbuild enters each listed subdirectory unconditionally, while each subdirectory Makefile decides whether to emit objects based on `CONFIG_*` symbols.

## Dependencies
It depends on kbuild directory semantics and the presence of the referenced subdirectories. Driver enablement remains controlled by each subdirectory's Makefile and Kconfig.

## Integration Points
This is the build counterpart to the top-level Rockchip Kconfig fragment. It connects the media platform build to the RGA, RKCIF, RKISP1, and RKVDEC build descriptions.

## Risks
Removing a directory entry prevents its selected driver from building. Adding direct objects here would bypass the existing per-driver organization. Missing referenced directories would cause build failures.

## Test/Build Signals
`make drivers/media/platform/rockchip/` should recurse into the subdirectories. Enabling `CONFIG_VIDEO_ROCKCHIP_RGA` or `CONFIG_VIDEO_ROCKCHIP_CIF` should produce the corresponding module/built-in objects.
