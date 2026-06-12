# Research: sources/linux/drivers/media/platform/ti/cal/Makefile

## Purpose
This Makefile builds the TI CAL driver composite object.

## Important APIs/Data Structures
`obj-$(CONFIG_VIDEO_TI_CAL) += ti-cal.o` gates the driver on `VIDEO_TI_CAL`. `ti-cal-y := cal.o cal-camerarx.o cal-video.o` links the core driver, camera RX bridge/PHY code, and video capture code into one object.

## Control Flow
When CAL is enabled, Kbuild compiles the three source files and links them into `ti-cal`. The camera RX implementation in this work item is therefore not a standalone module.

## Dependencies
The file depends on `VIDEO_TI_CAL` from the parent TI Kconfig and on the local source files being present. Cross-file symbols between `cal.o`, `cal-camerarx.o`, and `cal-video.o` are resolved inside the composite object.

## Integration Points
`cal-camerarx.c` provides subdevice/PHY functions used by the CAL core and video pipeline. The composite object aligns with the driver's split between shared device state, CSI-2 receiver setup, and capture video nodes.

## Risks
All three source files must compile together. A change in one file's exported internal helper prototypes can break the composite link even if the changed file builds alone.

## Test/Build Signals
Build with `CONFIG_VIDEO_TI_CAL=m` should produce a single `ti-cal` module containing `cal-camerarx.o`. Runtime testing of CAL probe and camera RX subdevice creation exercises this build wiring.
