# Research: sources/linux/drivers/usb/misc/ezusb.c

## Purpose
This file provides shared EZ-USB helper routines for drivers that need to reset Cypress/Anchor FX1 devices and download Intel HEX firmware into internal and external RAM.

## Important APIs/data structures
`struct ezusb_fx_type` describes an EZ-USB family by CPUCS reset register and maximum internal RAM address. The active FX1 descriptor is `ezusb_fx1`. Exported GPL APIs are `ezusb_fx1_set_reset()` and `ezusb_fx1_ihex_firmware_download()`.

Internal helpers include `ezusb_writememory()`, `ezusb_set_reset()`, and `ezusb_ihex_firmware_download()`. Vendor requests `WRITE_INT_RAM` and `WRITE_EXT_RAM` map to `0xA0` and `0xA3`.

## Control flow
Firmware download requests an Intel HEX firmware file, deasserts reset, writes records above the internal RAM limit with the external RAM request, asserts reset, writes internal RAM records with the internal RAM request, and finally deasserts reset so the downloaded CPU code runs.

Reset-only callers go through `ezusb_fx1_set_reset()`, which writes one byte to CPUCS through a vendor control request.

## Dependencies
The file depends on USB core, firmware loading, Intel HEX parsing, endian conversion helpers, and the public header `linux/usb/ezusb.h`. It has no USB match table because it is a library module rather than a device driver.

## Integration points
Other kernel USB drivers link against the exported GPL symbols to load FX1 firmware. The firmware path is supplied by the caller, and all USB transfers operate on the caller's `struct usb_device`.

## Risks
The internal/external write order and reset polarity are hardware-sensitive. Error messages in the internal/external branches are worded opposite the branch in places, which can confuse debugging. FX2 support exists only in disabled code and is not exported. The helper assumes valid Intel HEX data from `request_ihex_firmware()`.

## Test/build signals
Build signals include exported symbols and module metadata. Runtime signals for consumers include successful firmware request, expected vendor writes to internal and external addresses, correct CPUCS reset transitions, and caller-visible negative errors when firmware or control transfers fail.
