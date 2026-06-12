# Research: sources/linux/drivers/i2c/busses/i2c-taos-evm.c

## Purpose
This file implements an I2C adapter for TAOS evaluation modules that expose an I2C controller over an RS232 serio link. It translates a small subset of SMBus transactions into ASCII commands sent over the serial port and optionally instantiates a known TSL2550 light sensor client for matching EVMs.

## Important APIs and Data Structures
`struct taos_data` embeds the I2C adapter, optional instantiated client, parser state, last target address, command/reply buffer, and current buffer position. Parser states are INIT, IDLE, EOFF, and RECV. The adapter algorithm supports `.smbus_xfer = taos_smbus_xfer` and functionality `I2C_FUNC_SMBUS_BYTE | I2C_FUNC_SMBUS_BYTE_DATA`.

The serio driver `taos_drv` provides `connect`, `disconnect`, and `interrupt` callbacks for devices matching `SERIO_RS232` and `SERIO_TAOSEVM`.

## Control Flow
On connect, the driver allocates state, opens the serio port, initializes the adapter, sends a reset command, waits up to two seconds for the identification response ending in `:`, extracts an adapter name containing `TAOS `, sends echo-off, waits for confirmation, registers the I2C adapter, and instantiates a `tsl2550` client when the adapter name identifies a TSL2550 EVM.

`taos_smbus_xfer` encodes the address, SMBus command, and data into ASCII using `@`, `$`, and `#` markers, avoids resending the address when unchanged, writes the command characters over serio, sends `>` for writes or `<` for reads, waits for a bracketed reply, then interprets `ACK`, `NAK`, or `xHH` read values. The serio interrupt handler is a simple state parser that fills the buffer until expected terminators and wakes a global wait queue.

## Dependencies
The driver depends on the serio subsystem, Linux I2C/SMBus core, wait queues, string parsing, and optional TSL2550 client creation through `i2c_new_client_device`.

## Integration Points
The file registers a serio driver rather than a platform device. Once connected, it registers an I2C adapter whose parent is the serio device. It integrates with the I2C client model by auto-creating a TSL2550 client for matching adapter names and unregistering it on disconnect.

## Risks
The global wait queue and serial parser state assume one outstanding command per device and simple serialized access. Transfer timeout is short at 150 ms and maps many malformed replies to `-EIO`. The ASCII buffer is fixed at 63 bytes and `sprintf` is used under controlled format sizes, so future protocol extensions must preserve bounds. Only SMBus byte and byte-data transactions are supported; standard I2C transfers are not.

## Test and Build Signals
Build requires serio and I2C support. Runtime validation needs a TAOS EVM or serio simulator covering reset identification, echo-off, adapter registration, address caching, SMBus byte and byte-data reads/writes, NAK handling, malformed read values, transaction timeout, and disconnect cleanup of client, adapter, and serio port.
