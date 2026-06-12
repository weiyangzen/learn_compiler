# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-cs53l32a.h

## Purpose
Declares the CS53L32A routing update hook for PVRUSB2 internal use.

## Important APIs/Data Structures
- Prototype: `void pvr2_cs53l32a_subdev_update(struct pvr2_hdw *, struct v4l2_subdev *);`
- Includes `pvrusb2-hdw-internal.h`.

## Control Flow
No executable flow. It makes the CS53L32A-specific update function visible to the driver component that dispatches subdevice updates.

## Dependencies
Depends on internal PVRUSB2 hardware definitions and V4L2 subdevice declarations through the included internal header.

## Integration Points
Included where PVRUSB2 subdevice update callbacks are declared or invoked for OnAir audio routing.

## Risks
The closing include-guard comment names `__PVRUSB2_AUDIO_CS53L32A_H`, while the guard itself is `__PVRUSB2_CS53L32A_H`; this is cosmetic but can confuse audits. The header exposes an internal-only interface.

## Test/Build Signals
Compiler agreement between callers and `pvrusb2-cs53l32a.c` is the primary signal.
