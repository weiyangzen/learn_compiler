# Research: sources/linux/drivers/staging/greybus/i2c.c

## Purpose
`i2c.c` exposes a Greybus I2C protocol CPort as a Linux `i2c_adapter`. It translates `i2c_msg` arrays into Greybus transfer requests and maps response bytes back into read messages.

## Important APIs/Data Structures
- `struct gb_i2c_device` owns the Greybus connection, gbphy device, cached functionality, and `i2c_adapter`.
- `gb_i2c_device_setup()` queries remote functionality.
- `gb_i2c_operation_create()` builds a compound Greybus transfer operation with descriptors followed by outbound data.
- `gb_i2c_decode_response()` copies read data from the Greybus response into Linux I2C buffers.
- `gb_i2c_algorithm` provides `.master_xfer` and `.functionality`.

## Control Flow
Probe creates and enables a Greybus connection for the gbphy CPort, queries functionality, initializes an I2C adapter, registers it, and drops gbphy runtime PM. Transfer calls create a Greybus operation sized for all messages and read responses, acquire runtime PM, send synchronously, decode response data on success, return the number of messages, and release the operation and PM reference. Remove resumes the device, deletes the adapter, disables/destroys the connection, and frees state.

## Dependencies
- gbphy runtime/device helpers from `gbphy.h`.
- Linux I2C core and Greybus operation APIs.
- Greybus I2C protocol definitions from `<linux/greybus.h>`.

## Integration Points
- Binds to `GREYBUS_PROTOCOL_I2C` through the gbphy bus.
- Registers an adapter named `Greybus i2c adapter` with `I2C_CLASS_HWMON`.
- Stores `gb_i2c_device` in both Greybus connection data and adapter data.

## Risks
- Functionality and transfer flag maps are identity functions, assuming Greybus and Linux bit definitions match.
- `msg_count` is capped at `U16_MAX`, but aggregate request/response sizes depend on Greybus allocation limits.
- Expected transfer errors `-EAGAIN` and `-ENODEV` are not logged, so repeated transient failures may be quiet.
- I2C callbacks can sleep because Greybus operations are synchronous.

## Test/Build Signals
- Build requires I2C core and gbphy symbols.
- Runtime tests should cover functionality query, mixed read/write transfers, too many messages, response decoding order, expected error handling, and disconnect while adapter clients exist.
