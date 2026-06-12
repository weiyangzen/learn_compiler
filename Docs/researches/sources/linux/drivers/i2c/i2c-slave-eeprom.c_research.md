# Research: sources/linux/drivers/i2c/i2c-slave-eeprom.c

## Purpose

This driver simulates common I2C EEPROM devices using the I2C slave framework. It exposes EEPROM contents through slave callbacks on the bus and through a sysfs binary attribute for direct inspection and modification.

## Important APIs/Data Structures

- `struct eeprom_data` stores the sysfs bin attribute, spinlock, current buffer index, address mask, address-byte count, write-index state, read-only flag, and backing buffer.
- `i2c_slave_eeprom_slave_cb` implements EEPROM-style address and data behavior for slave events.
- `i2c_slave_init_eeprom_data` loads initial contents from optional `firmware-name` or fills the buffer with `0xff`.
- `i2c_slave_eeprom_probe` allocates state, decodes device-id driver data, creates `slave-eeprom` sysfs data, and registers the slave callback.
- Device IDs encode EEPROM size, 16-bit addressing, and read-only variants with `I2C_SLAVE_DEVICE_MAGIC`.

## Control Flow

- Probe reads the matched device ID, computes buffer size, configures one-byte or two-byte address mode, sets read-only mode, initializes the buffer, creates the binary sysfs file, and calls `i2c_slave_register`.
- Write-received events first collect address bytes into `buffer_idx`; subsequent writes store data unless the model is read-only.
- Read-requested returns the byte at the current index; read-processed increments the index only after the previous byte was accepted by the master.
- STOP and new write requests reset address-byte collection state.
- Remove unregisters the slave callback and removes the sysfs binary file.

## Dependencies

- I2C slave core registration and event callbacks.
- Firmware loader for optional initial EEPROM contents.
- Sysfs binary attributes for userspace access to the backing buffer.
- Spinlocks protect the buffer against concurrent sysfs and bus-event access.

## Integration Points

- Instantiated as an I2C client with names such as `slave-24c02`, `slave-24c64`, and read-only variants.
- Bus-controller drivers must support I2C slave mode for registration to succeed.
- Tests can preload content with `firmware-name` and inspect or modify the simulated memory through `/sys/.../slave-eeprom`.

## Risks

- The driver intentionally does not support EEPROM types that consume multiple I2C addresses.
- A FIXME notes ambiguous behavior when only one byte of a 16-bit address is sent.
- The address mask assumes power-of-two buffer sizes represented by the supported EEPROM models.
- Read-only only blocks bus writes; the sysfs binary attribute is still created with write mode in this implementation.
- Slave callback context constrains locking and sleeping behavior.

## Test/Build Signals

- Build signal: requires I2C slave core, firmware loader, sysfs, and OF/module support.
- Runtime signal: slave registration succeeds and masters can perform address writes followed by sequential reads/writes.
- Sysfs signal: `slave-eeprom` has the expected size and mirrors bus-visible contents.
- Negative signal: adapters without slave support cause probe failure through `i2c_slave_register`.
