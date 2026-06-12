# Research: sources/linux/drivers/i2c/busses/i2c-ljca.c

## Purpose

This auxiliary-bus driver exposes Intel La Jolla Cove Adapter USB-to-I2C functions as Linux I2C adapters. It converts I2C messages into LJCA command packets sent over the parent USB LJCA transport.

## Important APIs/Data Structures

`struct ljca_i2c_rw_packet` is the packed command payload with adapter id, little-endian length, and variable data. `struct ljca_i2c_dev` stores the LJCA client handle, platform I2C info, adapter, and fixed 60-byte input/output buffers.

The command enum covers INIT, XFER, START, STOP, READ, and WRITE, though this driver uses raw START/READ/WRITE/STOP commands. Adapter quirks reject zero-length messages and cap read/write lengths at `LJCA_I2C_MAX_XFER_SIZE`, which is the 60-byte buffer minus packet header.

## Control Flow

Probe converts the auxiliary device to an LJCA client, obtains platform I2C info, fills adapter fields and quirks, names the adapter from auxiliary/parent device names and LJCA bus id, copies the firmware node, initializes the remote I2C channel to 400 kHz, registers the adapter, and clears ACPI dependencies when applicable.

For each I2C message, `ljca_i2c_xfer()` chooses read or write. Both paths issue START with target address and direction, then a pure read or write command, then STOP. Each command validates transport return length, response packet id, and response length before accepting success. Reads copy response data to the caller buffer, and writes require the returned length to match the requested write length.

## Dependencies

The file depends on the auxiliary bus, ACPI helpers, I2C core, bitfield helpers, and the LJCA USB transport namespace. It calls `ljca_transfer()` for all hardware communication and imports the `"LJCA"` namespace.

## Integration Points

The auxiliary device ID is `"usb_ljca.ljca-i2c"`. Parent LJCA code supplies `struct ljca_i2c_info` as platform data and handles USB transport. The adapter exposes firmware nodes for ACPI/device dependency resolution.

## Risks

The implementation treats each `i2c_msg` as its own START/STOP operation, so combined-message semantics depend on how clients use separate messages and may not preserve repeated-start behavior across messages. Transfer size is limited to 57 bytes by fixed packet buffers. Only 7-bit target addresses are used in packet formatting. STOP failures are logged only at debug level and cannot change the already computed read/write return after the STOP call.

## Test/Build Signals

Build signals include successful compilation with LJCA headers and namespace import. Runtime signals are successful auxiliary probe, `ljca_i2c_init()` completion, adapter registration, ACPI dependency clearing when present, and no packet id/length mismatch debug messages during read/write traffic.
