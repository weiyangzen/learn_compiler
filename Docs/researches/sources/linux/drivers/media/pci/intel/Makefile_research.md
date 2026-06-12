# Research: sources/linux/drivers/media/pci/intel/Makefile

## Purpose
This Makefile wires Intel media PCI driver subdirectories and the IPU bridge helper into Kbuild.

## Important APIs/Data Structures
It builds `ipu-bridge.o` when `CONFIG_IPU_BRIDGE` is enabled, always descends into `ipu3/` and `ivsc/`, and descends into `ipu6/` when `CONFIG_VIDEO_INTEL_IPU6` is enabled.

## Control Flow
Kbuild evaluates object and subdirectory entries according to configuration symbols. `obj-y` subdirectories still rely on their own Makefiles and Kconfig-gated objects.

## Dependencies
It depends on the Intel media source tree layout and config symbols defined in the corresponding Kconfig files.

## Integration Points
`ipu-bridge.o` provides exported symbols for Intel IPU camera drivers. The `ipu3`, `ivsc`, and `ipu6` subdirectories provide hardware drivers and related support.

## Risks
Always descending into `ivsc/` and `ipu3/` assumes those subdirectories have correct internal gating. Moving or renaming bridge code requires updating both this Makefile and Kconfig consumers.

## Test/Build Signals
Successful allmodconfig or targeted IPU builds validate the object/subdirectory relationships.
