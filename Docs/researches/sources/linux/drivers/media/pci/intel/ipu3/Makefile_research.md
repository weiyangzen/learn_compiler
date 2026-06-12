# Research: sources/linux/drivers/media/pci/intel/ipu3/Makefile

## Purpose
This Makefile builds the Intel IPU3 CIO2 driver object.

## Important APIs/Data Structures
It maps `CONFIG_VIDEO_IPU3_CIO2` to `ipu3-cio2.o`.

## Control Flow
Kbuild compiles the CIO2 object when the Kconfig symbol is enabled as built-in or module.

## Dependencies
It depends on `VIDEO_IPU3_CIO2` from `ipu3/Kconfig` and the source file layout in this directory.

## Integration Points
The object provides the PCI CSI-2 receiver driver that can integrate with the Intel IPU bridge and V4L2 media controller stack.

## Risks
The file is intentionally minimal; future multi-object splitting would need expansion here.

## Test/Build Signals
Successful targeted build of `ipu3-cio2.o` confirms the Makefile path and Kconfig symbol are correct.
