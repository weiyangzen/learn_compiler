# Research: sources/linux/drivers/macintosh/macio_sysfs.c

## Purpose
`macio_sysfs.c` defines default sysfs attributes for MacIO devices.

## Important APIs/Data Structures
- Read-only device attributes: `name`, `type`, `compatible`, `modalias`, and `devspec`.
- `macio_dev_group` collects those attributes.
- `macio_dev_groups` is exported as an attribute-group array consumed by `macio_bus_type`.

## Control Flow
Each show function formats one Open Firmware property or derived value into the sysfs buffer. `compatible_show()` iterates the NUL-separated compatible property. The file has no init function; `macio_asic.c` references `macio_dev_groups` when registering the bus.

## Dependencies
It depends on OF node helpers, OF device modalias formatting, Linux device attributes, and `asm/macio.h` conversion helpers.

## Integration Points
All devices on the MacIO bus inherit these attributes through the bus type's `.dev_groups`. Userspace module loading can consume `modalias`; diagnostics can inspect OF identity through the other files.

## Risks
`compatible_show()` increments `buf` by cumulative `length` rather than the just-written string length, which can make subsequent writes skip too far. The code assumes `dev->of_node` is valid for `name` and `type`.

## Test/Build Signals
Build is validated by resolving `macio_dev_groups` in `macio_asic.c`. Runtime checks are readable sysfs files under MacIO device directories and correct OF modalias strings for module matching.
