# Research: sources/linux/drivers/i2c/busses/i2c-opal.c

## Purpose
`i2c-opal.c` exposes IBM OPAL firmware-provided I2C buses as Linux I2C adapters on Power systems. Instead of driving hardware registers directly, it packages I2C and SMBus operations into OPAL asynchronous firmware requests.

## Important APIs/Data Structures
The driver uses `struct opal_i2c_request` for firmware requests and regular `struct i2c_adapter` instances for Linux integration. Important functions are `i2c_opal_translate_error()`, `i2c_opal_send_request()`, `i2c_opal_xfer()`, `i2c_opal_smbus_xfer()`, `i2c_opal_probe()`, and `i2c_opal_init()`.

The adapter algorithm supports raw I2C transfer, SMBus transfer, and functionality reporting. Adapter quirks restrict combined messages to write-first, same-address, and a first message length of up to four bytes.

## Control Flow
Module init first checks `FW_FEATURE_OPAL`; without OPAL firmware the driver does not register. Probe requires an OF node with `ibm,opal-id`, allocates an adapter, stores the OPAL bus ID in `algo_data`, sets quirks and OF linkage, names the adapter from `ibm,port-name` or `opal`, and calls `i2c_add_adapter()`.

Raw transfers accept one-message raw read/write or two-message SMBus-style write-then-read/write. They fill request type, address, subaddress, byte count, and real-address buffer pointer, then call `i2c_opal_send_request()`. SMBus transfers handle quick, byte, byte data, word data, and I2C block data, including local endian packing for word data. Firmware completion uses OPAL async tokens and maps firmware result codes to Linux errno values.

## Dependencies
The file depends on PowerPC OPAL firmware APIs, async token handling, physical address translation with `__pa()`, OF platform devices, and the I2C core. It is meaningful only on systems advertising OPAL firmware support.

## Integration Points
Device-tree compatible is `ibm,opal-i2c`. Required property `ibm,opal-id` identifies the firmware bus; optional `ibm,port-name` names the adapter. The adapter exposes I2C plus selected SMBus operations and delegates actual bus access to OPAL firmware.

## Risks
Buffers passed to firmware use physical addresses, so request lifetime and memory accessibility must remain valid until OPAL completion. Only simple one- or two-message raw transfers are supported; complex I2C sequences are intentionally rejected by adapter quirks. Firmware error mapping is coarse for unknown codes. `i2c_opal_smbus_xfer()` uses a small stack buffer for word operations during synchronous wait, which is safe only because the request completes before return.

## Test/Build Signals
Build on PowerPC with OPAL headers and platform bus support. Runtime signals include driver registration only when OPAL firmware is present, successful probe of `ibm,opal-i2c` nodes, correct adapter naming, raw one-message and write-then-read transfers, SMBus quick/byte/word/block operations, and expected errno translation for injected OPAL timeout, NACK, arbitration loss, and stop errors.
