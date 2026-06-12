# Research: sources/linux/drivers/pnp/isapnp/proc.c

## Purpose
This file exposes ISA PnP logical-device configuration registers through `/proc/bus/isapnp` when procfs support is enabled.

## Important APIs/data structures
- `isapnp_proc_bus_dir` stores the root proc directory.
- `isapnp_proc_bus_read()` reads up to 256 configuration bytes for a logical device.
- `isapnp_proc_bus_proc_ops` provides fixed-size seek/read operations.
- `isapnp_proc_init()` creates the root directory and per-card/per-device proc entries.

## Control flow
Initialization creates `/proc/bus/isapnp`, iterates all devices in `isapnp_protocol`, creates a card directory named by card number, and creates a device file named by logical-device number. Reads call `isapnp_cfg_begin()`, read consecutive registers with `isapnp_read_byte()`, call `isapnp_cfg_end()`, and update the file position.

## Dependencies
The file depends on procfs, ISA PnP exported configuration helpers, and the PNP card/device model. It assumes devices have card associations from ISA PnP enumeration.

## Integration points
`isapnp_init()` calls `isapnp_proc_init()` after building the device list. Userspace can inspect raw ISA PnP configuration bytes through the proc entries.

## Risks
This is a raw hardware inspection interface; reads enter ISA PnP configuration mode and access 256 registers. If config begin/end pairing fails, card state could be disturbed. It does not implement cleanup in this file.

## Test/build signals
With `CONFIG_ISAPNP=y` and `CONFIG_PROC_FS=y`, `/proc/bus/isapnp/<card>/<device>` entries should exist for detected ISA PnP devices, have size 256, support fixed-size seek, and return register bytes.
