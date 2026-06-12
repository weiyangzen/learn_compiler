# Research: sources/linux/include/linux/mfd/wcd934x/wcd934x.h

## Purpose
This header defines the core driver data structure for the WCD934x codec MFD device.

## Important APIs/data structures
`WCD934X_MAX_SUPPLY` fixes the regulator bulk array size at five supplies. `struct wcd934x_ddata` stores regulator bulk data, regmap IRQ chip data, regmap, external clock, owning device, and top-level IRQ number.

## Control flow
The header has no functions. It implies probe-time flow that enables/acquires supplies and external clock, initializes regmap and IRQ data, stores the device pointer, and exposes the shared structure to child codec/IRQ users.

## Dependencies
It includes clock, regulator consumer, regmap, and Slimbus headers. The Slimbus include signals that the device is integrated with Slimbus transport even though this structure is transport-light.

## Integration points
The WCD934x MFD core, codec, regulator, clock, and IRQ code share `struct wcd934x_ddata`. Register constants are provided by the companion `registers.h` header.

## Risks
The fixed supply count must match implementation supply-name arrays. Any code using this struct must handle clock/regulator lifetime correctly before touching regmap-backed audio registers.

## Test/build signals
Build signals include users compiling with regulator, clock, regmap, and Slimbus dependencies. Runtime signals include all five supplies resolved/enabled as expected, external clock availability, regmap IRQ setup, and valid top-level IRQ handling.
