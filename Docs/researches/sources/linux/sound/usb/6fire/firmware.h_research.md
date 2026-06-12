# Research: sources/linux/sound/usb/6fire/firmware.h

## Purpose
Defines the 6Fire firmware initialization interface and ready/not-ready status values.

## Important APIs/data structures
Declares enum values `FW_READY = 0` and `FW_NOT_READY = 1`, plus `usb6fire_fw_init(struct usb_interface *intf)`.

## Control flow
No implementation flow. Callers interpret a negative return as failure, `FW_NOT_READY` as firmware was uploaded and registration should wait for the device to re-enumerate, and `FW_READY` as safe to create ALSA resources.

## Dependencies
Includes `common.h` for USB interface type context.

## Integration points
Used by `chip.c` during probe before card creation.

## Risks
The non-negative state values are part of probe control flow; changing them can make firmware-upload probes incorrectly continue into ALSA initialization.

## Test/build signals
Build signal is successful use from `chip.c` and `firmware.c`. Runtime signal is correct branch behavior after cold-start firmware upload.
