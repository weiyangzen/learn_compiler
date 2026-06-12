# Research: sources/linux/drivers/i2c/busses/i2c-viperboard.c

## Purpose
This file implements the I2C controller child driver for Nano River Technologies Viperboard devices. It presents the MFD-provided USB device as an I2C adapter and translates I2C transfers into Viperboard-specific USB control and bulk messages.

## Important APIs and Data Structures
`struct vprbrd_i2c` embeds the `i2c_adapter` and stores a USB-capable bus-frequency parameter byte. The adapter uses `vprbrd_algorithm` and `vprbrd_quirks` with 2048-byte read/write limits. Protocol buffers and constants come from `linux/mfd/viperboard.h`. A module parameter `i2c_bus_freq` maps to Viperboard frequency codes.

## Control Flow
`vprbrd_i2c_init()` translates the frequency module parameter, then registers a platform driver. Probe obtains the parent `struct vprbrd`, configures adapter fields, sends the frequency control request, and registers the adapter. `vprbrd_i2c_xfer()` serializes each message with the parent mutex, uses bulk writes for outgoing data, address commands for target/length, bulk reads for incoming data, and a final control-status check. Read and write helpers split larger transfers into protocol-sized chunks.

## Dependencies
The driver depends on the Viperboard MFD core, USB control and bulk APIs, the I2C core, a shared parent buffer, and the parent device mutex.

## Integration Points
It registers as platform driver `viperboard-i2c` with `subsys_initcall()`. `adapter.algo_data` is the parent `struct vprbrd`, and the adapter parent is the platform child device.

## Risks
Probe calls `i2c_add_adapter()` without checking its return. The write path overwrites `ret` after `vprbrd_i2c_write()`, so a failed data write can be masked by the later address/status sequence. Large-transfer length encoding is specialized and easy to regress. USB communication and I2C protocol errors are collapsed into different error codes only after status polling.

## Test and Build Signals
Build requires the Viperboard MFD header, USB, platform, and I2C support. Runtime tests should cover every accepted frequency, read/write chunk boundaries, parent mutex serialization, protocol error reporting, and adapter removal.
