# Research: sources/linux/drivers/media/pci/cx18/cx18-i2c.h

## Purpose
This header declares cx18 I2C adapter lifecycle, subdevice registration, and subdevice lookup helpers.

## Important APIs/Data Structures
It declares `cx18_i2c_register()`, `cx18_find_hw()`, `init_cx18_i2c()`, and `exit_cx18_i2c()`. These operate on `struct cx18` and V4L2 subdevices.

## Control Flow
No runtime flow is present. Probe calls init, component setup calls registration and lookup, and removal calls exit.

## Dependencies
The including context must provide `struct cx18`, `struct v4l2_subdev`, and `u32`, normally through `cx18-driver.h`.

## Integration Points
`cx18-driver.c` uses these declarations during probe and teardown. Card hardware flags determine which indexes are passed to `cx18_i2c_register()`.

## Risks
The register helper takes a numeric hardware index rather than a bit mask, so callers must pass values aligned with `CX18_HW_*` bit positions. Prototype drift would break probe builds.

## Test/Build Signals
Build/link success confirms implementation availability. Runtime testing is subdevice detection and adapter cleanup.
