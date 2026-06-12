# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-eeprom.h

## Purpose
Declares the PVRUSB2 EEPROM analysis API.

## Important APIs/Data Structures
- Forward declares `struct pvr2_hdw`.
- Declares `int pvr2_eeprom_analyze(struct pvr2_hdw *);`.

## Control Flow
No runtime logic. It exposes the EEPROM parser entry point to hardware initialization code.

## Dependencies
No heavy includes; relies on a forward declaration for low coupling.

## Integration Points
Included by the hardware module that decides whether a device has a Hauppauge EEPROM and should be analyzed.

## Risks
The header does not document ownership or side effects; callers need to know that analysis mutates tuner, serial, and standard fields on the hardware object.

## Test/Build Signals
Compiler checks validate the function signature between caller and implementation.
