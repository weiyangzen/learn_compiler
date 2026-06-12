# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-cx2584x-v4l.h

## Purpose
Declares the CX25840/CX2584x routing update hook used by PVRUSB2 internals.

## Important APIs/Data Structures
- Prototype: `void pvr2_cx25840_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *sd);`
- Includes `pvrusb2-hdw-internal.h`.

## Control Flow
No runtime logic. It exposes the chip-specific routing adapter to the PVRUSB2 code that dispatches updates to V4L2 subdevices.

## Dependencies
Depends on internal hardware definitions and V4L2 subdevice types supplied through included headers.

## Integration Points
Used by subdevice initialization/update code for devices with `flag_has_cx25840`.

## Risks
Internal header inclusion keeps the interface tightly coupled to PVRUSB2 hardware state. Signature changes must remain synchronized with the implementation and dispatcher.

## Test/Build Signals
Build-time type checking confirms callers and implementation agree on the update function signature.
