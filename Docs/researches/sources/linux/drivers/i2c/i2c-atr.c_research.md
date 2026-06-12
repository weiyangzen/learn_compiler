# Research: sources/linux/drivers/i2c/i2c-atr.c

## Purpose
This file implements the I2C Address Translator core. It creates child I2C adapters whose client addresses are translated to aliases on a parent physical adapter, allowing remote channels behind address translators to share a bus without address collisions.

## Important APIs and Data Structures
Core data structures are `struct i2c_atr`, `struct i2c_atr_chan`, `struct i2c_atr_alias_pool`, and `struct i2c_atr_alias_pair`. Exported namespace APIs include `i2c_atr_new()`, `i2c_atr_delete()`, `i2c_atr_add_adapter()`, `i2c_atr_del_adapter()`, `i2c_atr_set_driver_data()`, and `i2c_atr_get_driver_data()`. The parent driver's `i2c_atr_ops` supplies `attach_addr()` and `detach_addr()`.

## Control Flow
`i2c_atr_new()` validates operations, allocates the ATR, mirrors parent algorithm capabilities, parses an optional `i2c-alias-pool`, and registers an I2C bus notifier. `i2c_atr_add_adapter()` creates a channel adapter, chooses a shared or per-channel alias pool, sets fwnode information, registers the adapter, and creates sysfs links. During transfers, `i2c_atr_master_xfer()` maps each message address to an alias, calls `i2c_transfer()` on the parent, then restores original addresses. SMBus transfers map a single address before calling `i2c_smbus_xfer()` on the parent.

## Dependencies
The core depends on I2C core adapters, bus notifiers, firmware node properties, mutexes, spinlocks, lockdep keys, bitmaps, sysfs links, and the parent ATR driver's attach/detach callbacks.

## Integration Points
Client add/remove notifications automatically attach and detach aliases for devices on ATR child adapters. Child adapters inherit parent retries, timeout, quirks, functionality, and bus locking through `i2c_atr_lock_ops`. Exported symbols are in namespace `I2C_ATR`.

## Risks
Dynamic alias replacement can evict non-fixed mappings when the pool is exhausted; mappings are fixed only within one transfer. Static mode refuses unmapped addresses unless passthrough is enabled. Error paths must restore original message addresses and release aliases, and sysfs link creation failures are warnings rather than fatal errors.

## Test and Build Signals
Build requires `linux/i2c-atr.h`, I2C core, property APIs, lockdep, and bitmap helpers. Runtime tests should cover shared and per-channel alias pools, dynamic replacement, static and passthrough flags, multi-message transfers with repeated addresses, SMBus transfers, notifier-driven attach/detach, adapter deletion, and sysfs link cleanup.
