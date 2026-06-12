# Research: sources/linux/samples/v4l/Makefile

## Purpose
Build the V4L2 PCI skeleton driver sample.

## Important APIs/Data Structures
Maps `CONFIG_VIDEO_PCI_SKELETON` to `v4l2-pci-skeleton.o`.

## Control Flow
Kbuild compiles the skeleton driver object when the config symbol is selected.

## Dependencies
Depends on V4L2, PCI, and videobuf2 dependencies expressed elsewhere.

## Integration Points
Connects the V4L sample driver source to the kernel build.

## Risks
No PCI IDs are active in the source, so building the module does not make it bind to hardware by default.

## Test/Build Signals
Successful build emits `v4l2-pci-skeleton.o` or a module.
