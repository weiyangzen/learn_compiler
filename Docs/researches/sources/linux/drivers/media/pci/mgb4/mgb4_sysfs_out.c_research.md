# Research: sources/linux/drivers/media/pci/mgb4/mgb4_sysfs_out.c

## Purpose
`mgb4_sysfs_out.c` implements sysfs attributes for MGB4 video output channels.

## Important APIs/Data Structures
It defines show/store handlers and FPDL3/GMSL output attribute arrays. Attributes include output ID, video source, display width/height, frame rate, sync polarities, pixel clock, sync widths, porch values, color mapping, and FPDL3 output width.

## Control Flow
Show handlers read cached VOUT state, FPGA registers, or serializer registers. Store handlers parse values, reject changes while the video device is busy where necessary, update register fields/I2C settings, and may reprogram output clocks or timing registers.

## Dependencies
It depends on VOUT structures, VIN loopback state for source selection, MGB4 register/CMT/I2C helpers, and Linux sysfs/device APIs.

## Integration Points
VOUT creation attaches the module-specific exported attribute array. Attributes complement V4L2 output ioctls with board-specific link and timing controls.

## Risks
Timing writes can produce invalid video output if width/height/porch/pixel-clock combinations are inconsistent. Source selection interacts with active input/output streaming state.

## Test/Build Signals
Runtime signals include expected sysfs controls, valid rejection on busy devices, observable output timing changes, and stable serializer operation after writes.
