# Research: sources/linux/include/linux/usb/ezusb.h

## Purpose
This header declares helper APIs for Cypress EZ-USB FX1 reset control and Intel HEX firmware download.

## Important APIs/Data Structures
The APIs are `ezusb_fx1_set_reset`, which toggles the FX1 reset bit through a USB device, and `ezusb_fx1_ihex_firmware_download`, which loads firmware from a named path.

## Control Flow
Callers typically hold/reset the device, download firmware records, and release reset so the device re-enumerates or runs uploaded firmware.

## Dependencies
It depends on `struct usb_device` from USB core declarations supplied by including code.

## Integration Points
USB device drivers for EZ-USB-based hardware use these helpers during probe or firmware loading.

## Risks
Firmware path errors, reset sequencing mistakes, or device disconnect during download can leave the device unusable until replug.

## Test/Build Signals
Signals include driver builds using the helper, firmware request/download tests, reset control success, and post-download enumeration.
