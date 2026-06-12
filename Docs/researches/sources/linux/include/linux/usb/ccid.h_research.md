# Research: sources/linux/include/linux/usb/ccid.h

## Purpose
This header defines the USB CCID smart-card interface class constant and packed CCID functional descriptor layout.

## Important APIs/Data Structures
`USB_INTERFACE_CLASS_CCID` identifies CCID interfaces. `struct ccid_descriptor` maps CCID descriptor fields including version, slot count, voltage support, protocols, clocks, data rates, IFSD, mechanical/features flags, message length, class request codes, LCD layout, PIN support, and busy slots.

## Control Flow
There is no executable logic. Parsers cast or copy descriptor bytes into the packed structure and interpret little-endian fields.

## Dependencies
It includes `linux/types.h`.

## Integration Points
USB smart-card drivers use it during descriptor parsing and capability negotiation.

## Risks
The packed descriptor must only be accessed after validating `bLength`. Little-endian multi-byte fields need conversion before comparison.

## Test/Build Signals
Signals include CCID driver builds and enumeration tests with smart-card readers exposing diverse clock/rate capabilities.
