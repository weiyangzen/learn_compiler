# Research: sources/linux/drivers/misc/ad525x_dpot.h

## Purpose
Defines the public contract and device encoding table for the AD525x digital potentiometer core. It lets bus-specific drivers identify device capabilities without duplicating per-chip feature logic.

## Important APIs/Data Structures
`DPOT_CONF()` packs feature flags, supported wipers, maximum position exponent, and unique id into one encoded device id. `DPOT_UID`, `DPOT_MAX_POS`, `DPOT_WIPERS`, and `DPOT_FEAT` unpack those fields. `enum dpot_devid` lists supported I2C and SPI parts. `struct ad_dpot_bus_ops` abstracts byte, register-byte, and register-word I/O. `struct ad_dpot_bus_data` binds the bus client pointer to those callbacks. Public functions are `ad_dpot_probe()` and `ad_dpot_remove()`.

## Control Flow
This header has no runtime flow, but it drives core behavior: bus front ends select an enum id, the core decodes its features, then it chooses which sysfs files and command encodings are valid for that chip.

## Dependencies
Depends only on `linux/types.h` and the kernel device model through forward declarations used by function prototypes.

## Integration Points
I2C and SPI wrapper drivers include this header to pass bus callbacks and device ids into the shared core. Register and command constants are consumed directly by `ad525x_dpot.c`.

## Risks
The packed id format is compact but brittle: changing bit positions or feature definitions would break all enum constants. Adding a new part requires selecting the right feature mix because the core uses these flags for user-visible sysfs and low-level command paths.

## Test/Build Signals
Build failures usually indicate mismatched callback prototypes or missing enum ids in front-end tables. Functional validation should confirm that each encoded part exposes the expected number of RDACs and only the sysfs files matching EEPROM, OTP, tolerance, and command features.
