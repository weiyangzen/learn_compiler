# Research: sources/linux/drivers/media/platform/ti/vpe/Makefile

## Purpose
This Makefile selects and composes the TI VPE/VIP helper and driver objects based on kernel configuration symbols. It maps feature Kconfig options to built objects for VPE, VPDMA, scaler, color-space converter, and VIP support.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_VIDEO_TI_VPE)`, `obj-$(CONFIG_VIDEO_TI_VPDMA)`, `obj-$(CONFIG_VIDEO_TI_SC)`, `obj-$(CONFIG_VIDEO_TI_CSC)`, and `obj-$(CONFIG_VIDEO_TI_VIP)`. Composite object variables map each module object to its implementation file: `ti-vpe-y := vpe.o`, `ti-vpdma-y := vpdma.o`, `ti-sc-y := sc.o`, `ti-csc-y := csc.o`, and `ti-vip-y := vip.o`.

## Control Flow
There is no runtime control flow. Build control is determined by Kbuild expansion: enabled configuration symbols add the corresponding `ti-*.o` target, and the `ti-*-y` variables specify which object files are linked into each target.

## Dependencies
The Makefile depends on kernel Kbuild semantics and the corresponding configuration symbols. It names `sc.o` and `csc.o`, which are part of this work item, and other VPE/VIP objects outside this report set.

## Integration Points
`CONFIG_VIDEO_TI_SC` builds the scaler helper from `sc.c`; `CONFIG_VIDEO_TI_CSC` builds the color-space converter helper from `csc.c`. `CONFIG_VIDEO_TI_VPE_DEBUG` adds `-DDEBUG`, enabling `dev_dbg()` output compiled in as dynamic debug-friendly logging.

## Risks
Incorrect object mappings can build a module without the expected implementation or omit helper modules required by higher-level VPE/VIP drivers. Debug flags affect logging volume and can change which debug code is compiled.

## Test/Build Signals
The primary signal is a successful kernel or module build under relevant combinations of `CONFIG_VIDEO_TI_*`. A useful matrix enables scaler and CSC separately and together, then verifies that `ti-sc.o` and `ti-csc.o` link and export their symbols.
