# Research: sources/linux/drivers/zorro/proc.c

## Purpose
Provides the procfs interface for enumerated Zorro devices.

## Important APIs/data structures
Important APIs are `proc_bus_zorro_read`, `zorro_seq_show`, `zorro_proc_attach_device`, and `zorro_proc_init`. It exposes per-slot binary `ConfigDev` files and a text `devices` sequence file.

## Control flow
During device initcall, Amiga systems with Zorro hardware create `/proc/bus/zorro`, add `devices`, and create one numeric entry per autoconfig slot. Per-device reads synthesize an Amiga `ConfigDev` from `struct zorro_dev`; sequence reads print slot, ID, resource start/length, and ROM type.

## Dependencies
Depends on procfs, seq_file, user copy helpers, Amiga hardware predicates, byte-order conversion, and global `zorro_autocon`/`zorro_num_autocon` populated by the bus probe.

## Integration points
Integrates with legacy userspace inspection paths in `/proc/bus/zorro` alongside sysfs support.

## Risks
The proc entry size is set to `sizeof(struct zorro_dev)` while reads expose `sizeof(struct ConfigDev)`, so users must understand the legacy ABI. Endianness conversion must match Amiga structures. Initialization assumes Zorro enumeration has populated globals.

## Test/build signals
Build signal is `CONFIG_PROC_FS` compiling `proc.o`. Runtime signals are `/proc/bus/zorro/devices` contents and readable per-slot config records on Amiga Zorro systems.
