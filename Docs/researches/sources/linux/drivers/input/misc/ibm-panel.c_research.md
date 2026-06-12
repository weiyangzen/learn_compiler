# Research: sources/linux/drivers/input/misc/ibm-panel.c

## Purpose

This file implements an IBM operation panel input driver. It registers as an I2C slave, accepts fixed-length command packets from the panel controller, validates checksums, and reports one of three panel buttons through the Linux input subsystem.

## Important APIs/Data Structures

`struct ibm_panel` stores the current packet index, 11-byte command buffer, three keycodes, a spinlock protecting command assembly, and the input device. The checksum is a ones-complement style sum calculated by `ibm_panel_calculate_checksum()`.

The driver uses `i2c_slave_register()`, `i2c_slave_unregister()`, `i2c_get_clientdata()`, `devm_input_allocate_device()`, `device_property_read_u32_array()`, `input_set_capability()`, `input_report_key()`, and `input_sync()`.

## Control Flow

Probe allocates state, initializes the spinlock, allocates input, reads the optional `linux,keycodes` array, falls back to `BTN_NORTH`, `BTN_SOUTH`, and `BTN_SELECT`, enables the configured keys, registers input, saves client data, and registers the I2C slave callback.

The I2C slave callback accumulates bytes on `I2C_SLAVE_WRITE_RECEIVED`, resets the index on write start or after stop, returns `0xff` for reads, and processes a command on STOP only if exactly 11 bytes were received. Processing validates the header bytes, verifies checksum, extracts the lower nibble of command byte 2 as the button index, and reports press/release based on bit 7 of the same byte.

## Dependencies

The driver depends on I2C slave support, input core, firmware properties, spinlocks, and OF matching for `ibm,op-panel`.

## Integration Points

The I2C driver is named `ibm-panel`. Firmware can provide `linux,keycodes` with exactly three entries. Userspace receives an input device on the I2C bus with the configured button keycodes.

## Risks

The header validation uses `if (command[0] != 0xff && command[1] != 0xf0)`, which only rejects when both header bytes differ; packets with one matching and one invalid byte pass that check. Overlong commands set the index to `U8_MAX` and are rejected at STOP. Packet assembly occurs under a spinlock while input reporting can happen from the callback path.

## Test/Build Signals

Build requires I2C slave and input support. Runtime tests should validate slave registration, command size rejection, checksum rejection, configured and default keycodes, press/release reporting for each valid button index, and read transactions returning `0xff`.
