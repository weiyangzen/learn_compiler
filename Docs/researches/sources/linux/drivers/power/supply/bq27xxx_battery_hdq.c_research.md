# Research: sources/linux/drivers/power/supply/bq27xxx_battery_hdq.c

## Purpose
This file is the HDQ/1-wire transport wrapper for BQ27000-compatible BQ27xxx battery gauges. It registers a W1 family, reads gauge registers over the HDQ command format, and delegates all power-supply behavior to the shared BQ27xxx core.

## Important APIs/Data Structures
The file defines the W1 family id `W1_FAMILY_BQ27000`, HDQ read/write command bits, module parameter `F_ID`, `w1_bq27000_read()`, `bq27xxx_battery_hdq_read()`, W1 family ops, and the `bq27xxx_battery_hdq_family` object.

Each discovered W1 slave gets a `struct bq27xxx_device_info` with `chip = BQ27000`, `name = "bq27000-battery"`, and only the `.read` bus callback populated. Setup and teardown are performed by `bq27xxx_battery_setup()` and `bq27xxx_battery_teardown()`.

## Control Flow
Module init optionally overrides the W1 family id from `F_ID`, then registers the family with the W1 core. When a matching slave appears, `add_slave` allocates device info, stores it as driver data, assigns the HDQ read callback, and calls the shared BQ27xxx setup path. Register reads send `HDQ_CMD_READ | reg` while holding the W1 master bus mutex. Two-byte reads read the upper byte, lower byte, and upper byte again until the upper byte is stable or a retry timeout expires. Slave removal calls shared teardown, and module exit unregisters the W1 family.

## Dependencies
The wrapper depends on the W1 subsystem, W1 master locking and byte I/O, module parameters, device-managed allocation, and the exported BQ27xxx shared-core APIs.

## Integration Points
This transport is a consumer of `bq27xxx_battery.c`. It supplies the low-level read operation and identity only; all property handling, polling, health, capacity, and PM behavior comes from the common core. The module alias `w1-family-1` enables W1 family autoloading for the default family id.

## Risks
The transport is read-only, so shared-core features requiring writes or bulk data-memory access are unavailable. HDQ two-byte values can change between byte reads; the retry logic reduces but does not eliminate race or bus-error exposure. The optional `F_ID` parameter can bind the driver to a nonstandard family id, which is useful for boards but can also match unintended W1 devices. A raw `0xff` flags read is treated specially by the common core as a BQ27000 HDQ read error.

## Test/Build Signals
Build signals are successful compilation with W1 and the BQ27xxx core exports. Runtime signals include W1 family registration, add/remove slave callbacks, a registered `bq27000-battery` power supply, stable two-byte register reads, polling from the shared core, and clean teardown when the W1 slave disappears or the module exits.
