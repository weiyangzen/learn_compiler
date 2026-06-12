# Research: sources/linux/drivers/i2c/i2c-smbus.c

## Purpose

This module implements SMBus protocol extensions beyond core SMBus transactions: SMBALERT handling, helper scheduling for bus-driver alert interrupts, optional slave-mode SMBus host-notify support, and DMI-based SPD EEPROM instantiation.

## Important APIs/Data Structures

- `struct i2c_smbus_alert` stores the work item and Alert Response Address client.
- `struct alert_data` carries the alerting address, protocol type, and alert data bit.
- `smbalert_driver` binds the `smbus_alert` I2C client created by the core helper at address `0x0c`.
- `i2c_handle_smbus_alert` schedules alert handling from non-sleeping contexts.
- When slave support is enabled, `i2c_new_slave_host_notify_device` and `i2c_free_slave_host_notify_device` create and destroy a slave client at host-notify address `0x08`.
- DMI helpers export `i2c_register_spd_write_disable` and `i2c_register_spd_write_enable`.

## Control Flow

- SMBALERT probe allocates alert state, finds an IRQ from platform data, named firmware IRQ, or `smbalert` GPIO, initializes work, optionally requests a threaded IRQ, and stores client data.
- The threaded handler repeatedly reads the Alert Response Address via `i2c_smbus_read_byte`, decodes address and data bit, then walks adapter child clients to call the matching driver's `alert` callback.
- If the same unhandled address repeats, it calls all alert-capable drivers once and stops to avoid an endless loop.
- `i2c_handle_smbus_alert` schedules the same handling through workqueue for bus drivers that detect alerts themselves.
- Host-notify support registers a slave client; its callback collects the notifying address over three received bytes and calls `i2c_handle_smbus_host_notify`.
- SPD registration inspects DMI memory-device records, chooses the appropriate SPD driver name by memory type, and scans possible SPD addresses.

## Dependencies

- I2C core client lookup, SMBus byte reads, slave registration, and host-notify IRQ handling.
- GPIO, IRQ, workqueue, device property, DMI, and module APIs.
- Client drivers may provide `.alert` callbacks in their `struct i2c_driver`.
- Optional `CONFIG_I2C_SLAVE` and `CONFIG_DMI` guard host-notify and SPD paths.

## Integration Points

- `i2c-core-smbus.c` creates the `smbus_alert` client and calls setup during adapter registration.
- Bus drivers can call `i2c_handle_smbus_alert` from their own interrupt handlers.
- Client drivers receive alert notifications through their `alert` callback.
- Memory subsystem/platform code can call the SPD helpers to instantiate DIMM EEPROM clients automatically.

## Risks

- Alert handling assumes 7-bit SMBus alert protocol; ten-bit clients are skipped.
- A device that does not clear its alert can cause repeated ARA responses, mitigated only by the repeated-address fallback.
- IRQ discovery differs between platform data, named firmware interrupt, and GPIO fallback.
- Host-notify slave support only keeps the address byte and ignores the data parameter due to current callback limitations.
- SPD instantiation intentionally skips unsupported or mixed memory types and may probe only up to eight slots.

## Test/Build Signals

- Build signal: module compiles with optional slave and DMI code paths.
- Runtime signal: an adapter with SMBALERT resources logs support and alerting clients receive `.alert` calls.
- Host-notify signal: writes to slave address `0x08` trigger `i2c_handle_smbus_host_notify`.
- SPD signal: supported DMI memory types instantiate `spd`, `ee1004`, or `spd5118` clients at `0x50+N`.
