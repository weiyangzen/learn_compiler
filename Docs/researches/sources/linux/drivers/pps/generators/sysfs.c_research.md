# Research: sources/linux/drivers/pps/generators/sysfs.c

## Purpose
This file provides the sysfs attributes for PPS generator devices.

## Important APIs/Data Structures
It defines read-only `system` and `time` attributes and write-only `enable`. `pps_gen_groups[]` exports the attribute group consumed by the `pps-gen` class in `pps_gen.c`.

## Control Flow
Reading `system` reports whether the generator uses the system clock. Reading `time` calls the generator's `get_time()` callback and prints seconds plus nanoseconds. Writing `enable` parses a boolean, calls the generator's `enable()` callback, updates `pps_gen->enabled` on success, and returns the write count.

## Dependencies
The code depends on the device model, sysfs helpers, string-to-bool parsing, and `linux/pps_gen_kernel.h` callback definitions.

## Integration Points
`pps_gen.c` assigns `pps_gen_groups` to the generator class, so every generator device gets these attributes. Concrete generator drivers supply the actual enable and time behavior through `struct pps_gen_source_info`.

## Risks
The sysfs enable path duplicates enable-state updates also done by the ioctl path. There is no readback `enabled` attribute here, so userspace must track enable intent or rely on driver-specific event behavior. A generator with a failing `get_time()` callback makes `time` reads fail directly.

## Test/Build Signals
Runtime signals include `enable`, `time`, and `system` files under each `/sys/class/pps-gen/pps-genN` device. Writing valid booleans should call the driver enable callback; malformed booleans should return parse errors.
