# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-audio.h

## Purpose
Declares the MSP3400 routing update hook used internally by the PVRUSB2 driver.

## Important APIs/Data Structures
- Forward-facing prototype: `void pvr2_msp3400_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *);`
- Includes `pvrusb2-hdw-internal.h` for `struct pvr2_hdw` context.

## Control Flow
No runtime flow is implemented in the header. It allows other PVRUSB2 modules to call the audio subdevice update function when input routing changes.

## Dependencies
Depends on internal PVRUSB2 hardware definitions and V4L2 subdevice type declarations via included headers.

## Integration Points
Included by modules that need to register or invoke the MSP3400-specific routing adapter.

## Risks
Including the internal hardware header from a small public-ish header increases coupling. Any signature change must be matched with `pvrusb2-audio.c`.

## Test/Build Signals
Compiler checks ensure callers and implementation agree on the hook signature.
