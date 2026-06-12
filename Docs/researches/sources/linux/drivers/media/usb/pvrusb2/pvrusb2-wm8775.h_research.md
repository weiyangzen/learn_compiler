# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-wm8775.h

## Purpose
This header declares the pvrusb2 hook for updating WM8775 audio ADC subdevice routing.

## Important APIs/data structures
It includes `pvrusb2-hdw-internal.h` and declares `pvr2_wm8775_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *sd)`.

## Control flow
There is no executable flow. The declaration supports caller-side dispatch from pvrusb2 hardware state changes to the WM8775 update implementation.

## Dependencies
The header depends on pvrusb2 internal hardware definitions and V4L2 subdevice type visibility.

## Integration points
It is the compile-time link between pvrusb2 subdevice management and `pvrusb2-wm8775.c`.

## Risks
The API exposes internal pvrusb2 hardware state and should remain scoped to the driver. Signature changes need coordinated updates in the hardware/subdevice caller.

## Test/build signals
Successful compilation of pvrusb2 code that references WM8775 subdevice updates is the primary signal. Runtime validation belongs to the C file's audio routing behavior.
