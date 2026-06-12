# Research: sources/linux/drivers/i2c/busses/i2c-cgbc.c

## Purpose
This file implements two I2C adapters backed by the Congatec Board Controller command interface: a general-purpose bus and a power-management bus. It translates Linux I2C messages into CGBC command packets with bounded read/write chunk sizes.

## Important APIs/Data Structures
- `struct cgbc_i2c_data` holds the parent `cgbc_device_data`, adapter, active message pointer, message count, position, and transfer state.
- `struct i2c_algo_cgbc_data` identifies the CGBC bus ID and stores read timing.
- `struct cgbc_i2c_transfer` is the encoded command model for start/stop/read/write/address/data fields.
- `cgbc_i2c_algorithm` provides `.xfer` and `.functionality`.

## Control Flow
Probe copies one of two static adapter templates based on `pdev->id`, sets the parent and adapter data, programs default 100 kHz frequency through CGBC commands, and registers a numbered adapter. A transfer initializes state and loops until all messages finish, an error occurs, or a one-second inactivity timeout expires. `cgbc_i2c_xfer_msg()` checks controller status, decides whether START is needed, chunks reads to 31 bytes and writes to 32 bytes, sends command packets, polls read readiness, fetches read data, advances position/message state, and marks DONE.

## Dependencies
The driver depends on the parent MFD CGBC interface via `cgbc_command()`, platform devices, I2C core, and `read_poll_timeout()`. It does not access hardware registers directly.

## Integration Points
It is a child of a Congatec board-controller MFD device and uses parent drvdata. It registers platform driver name `cgbc-i2c` and module alias `platform:cgbc_i2c`, exposing I2C plus SMBus emulation except SMBus quick.

## Risks
Only 7-bit I2C addressing is encoded through `i2c_8bit_addr_from_msg()`. Timing depends on board-controller firmware and the computed `read_maxtime_us`. Stop handling is tied to remaining message count; multi-message edge cases need careful validation. Frequency programming falls back to 100 kHz for invalid requests.

## Test/Build Signals
Test both adapter IDs, invalid frequency fallback, busy-status retry, chunk boundaries at 31/32 bytes, read polling timeout, multi-message write-read sequences, SMBus emulation excluding quick, and parent MFD command failure propagation.
