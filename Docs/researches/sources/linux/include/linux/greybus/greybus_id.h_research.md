# Research: sources/linux/include/linux/greybus/greybus_id.h

## Purpose
This header defines Greybus bundle ID table entries used for matching Greybus drivers to devices.

## Important APIs/Data Structures
`struct greybus_bundle_id` contains match flags, vendor, product, class, and aligned `driver_info`. Match bits are `GREYBUS_ID_MATCH_VENDOR`, `GREYBUS_ID_MATCH_PRODUCT`, and `GREYBUS_ID_MATCH_CLASS`.

## Control Flow
Drivers declare arrays of `greybus_bundle_id` entries, commonly using macros from `greybus.h`. The Greybus bus match logic compares only the fields selected by `match_flags` and passes the matched ID to the driver's probe callback.

## Dependencies
The header depends on Linux integer types and `mod_devicetable.h` for module/device-table compatibility.

## Integration Points
It is included by the top-level Greybus driver API and by Greybus protocol drivers that publish ID tables for automatic module matching.

## Risks
Incorrect match flags can make a driver bind too broadly or never bind. `driver_info` is ABI-sensitive for modules and must remain aligned as declared.

## Test/Build Signals
Build signals include ID tables compiling in Greybus drivers. Runtime signals include correct driver autoload/matching for vendor/product and class-based bundle IDs.
