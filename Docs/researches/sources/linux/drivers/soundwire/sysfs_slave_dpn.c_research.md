# Research: sources/linux/drivers/soundwire/sysfs_slave_dpn.c

## Purpose
This file builds SoundWire slave sysfs groups for per-data-port properties. For every advertised source or sink port in `sdw_slave->prop.source_ports` and `sink_ports`, it creates a `dpN_src` or `dpN_sink` group with read-only attributes describing the matching `struct sdw_dpn_prop` entry.

## Important APIs/Data Structures
- `struct dpn_attribute` wraps `struct device_attribute` with the data port number, direction, and output format needed by the generic show handlers.
- `sdw_dpn_attr()` and `sdw_dpn_array_attr()` generate scalar and array sysfs show/allocation functions for fields in `struct sdw_dpn_prop`.
- `SDW_DPN_ATTRIBUTES` is a hard-coded count for the 15 generated attributes and is checked at runtime during group construction.
- `sdw_slave_sysfs_dpn_init()` is the exported entry point used by SoundWire slave setup code.

## Control Flow
`sdw_slave_sysfs_dpn_init()` exits early when a slave has no source or sink ports. It iterates set bits in `source_ports` and `sink_ports`, calling `add_all_attributes()` for each port and direction. `add_all_attributes()` allocates an attribute pointer table, allocates each `dpn_attribute`, verifies the expected count, creates a group name such as `dp3_src`, and registers it with `devm_device_add_group()`. Attribute reads find the requested port by walking set bits in the relevant port mask, then indexing the corresponding compact DPN property array.

## Dependencies
The file depends on the Linux device/sysfs APIs, SoundWire core types from `linux/soundwire/sdw.h` and `sdw_type.h`, and local SoundWire headers `bus.h` and `sysfs_local.h`. Memory and sysfs lifetimes are devres-managed through `devm_kzalloc()`, `devm_kcalloc()`, `devm_kasprintf()`, and `devm_device_add_group()`.

## Integration Points
The sysfs groups expose `struct sdw_slave` static capability data to user space. The code assumes the source and sink bitmasks align with `src_dpn_prop` and `sink_dpn_prop` array ordering. It integrates through `dev_to_sdw_dev()` and the SoundWire slave device model rather than registering an independent driver.

## Risks
The hard-coded `SDW_DPN_ATTRIBUTES` count must be updated whenever attributes are added or removed. The generated show handlers use `sprintf()` and trust that the SoundWire property arrays contain entries for every advertised bit. Array attributes append repeated values using the same format string, so each value appears on its own line for the current formats.

## Test/Build Signals
The built-in count mismatch check catches attribute-list editing errors at runtime. Build coverage requires SoundWire sysfs code to see `struct sdw_dpn_prop` fields named by the macros. Useful validation is booting a SoundWire slave with source and sink ports and checking that each `dpN_src`/`dpN_sink` sysfs group appears with 15 readable files.
