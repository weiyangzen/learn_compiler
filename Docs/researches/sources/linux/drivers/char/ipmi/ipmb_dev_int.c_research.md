# Research: sources/linux/drivers/char/ipmi/ipmb_dev_int.c

## Purpose
Provides a userspace-facing IPMB device interface for a satellite management controller. It exposes incoming IPMB requests through a miscdevice queue and lets userspace send replies or outbound messages over I2C/SMBus.

## Important APIs/Data Structures
- `struct ipmb_msg`: packed IPMB frame layout used by the userspace ABI.
- `struct ipmb_request_elem`: queue node for pending requests.
- `struct ipmb_dev`: I2C client, miscdevice, current receive buffer, request queue, locking, wait queue, and a boolean selecting raw I2C vs SMBus formatting.
- File ops:
  - `ipmb_read()`: dequeue next received IPMB request.
  - `ipmb_write()`: transmit a frame either with raw `i2c_transfer()` or `i2c_smbus_write_block_data()`.
  - `ipmb_poll()`: signals readability when queued requests exist.
- Slave path: `ipmb_slave_cb()` accumulates incoming bytes and hands complete valid requests to `ipmb_handle_request()`.

## Control Flow
- Probe allocates state, initializes queueing primitives, names the miscdevice as `ipmb-<adapternr>`, registers it, latches the `i2c-protocol` property, and registers an I2C slave callback.
- Slave callback prepends the responder address on write start, stores subsequent bytes, and on stop verifies minimum length and checksum before queueing the request.
- Userspace reads block until the queue is nonempty unless opened `O_NONBLOCK`.
- Userspace writes validate size, parse routing fields, and choose between raw I2C transfer and SMBus block write encoding.

## Dependencies
- I2C slave support, miscdevice, wait queues, list management, ACPI/I2C device matching.

## Integration Points
- Registers as I2C driver `ipmb-dev` with ACPI ID `IPMB0001`.
- Serves as a BMC/satellite userspace ABI layered directly on top of I2C slave traffic.

## Risks
- Request queue has a hard cap of 256; excess requests are silently dropped in `ipmb_handle_request()`.
- The transmit path allocates a temporary copy of `struct i2c_client` for SMBus writes, which is unusual but localized.
- There is no explicit cleanup of queued unread requests during remove.

## Test/Build Signals
- Build requires `I2C_SLAVE`.
- Functional tests should cover checksum acceptance, queue backpressure, raw-I2C vs SMBus transmit formatting, and nonblocking reads.
