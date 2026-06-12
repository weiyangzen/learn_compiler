# Research: sources/linux/drivers/staging/greybus/raw.c

## Purpose
`raw.c` implements the Greybus Raw protocol as a character device. Userspace can write raw messages to the module and read unsolicited raw messages received from the Greybus connection.

## Important APIs/Data Structures
- `struct gb_raw` stores the connection, receive list, queued byte count, locks, disconnected flag, cdev, and device.
- `struct raw_data` is a queued received packet with flexible data.
- `receive_data()` validates and queues incoming packets.
- Character-device operations: `raw_open()`, `raw_write()`, and `raw_read()`.
- Constants bound minors and packet/queue sizes: `NUM_MINORS`, `MAX_PACKET_SIZE`, and `MAX_DATA_SIZE`.

## Control Flow
Module init registers class `gb_raw`, allocates a char-device region, and registers the Greybus driver. Probe requires one raw CPort, allocates a minor and device, creates/enables a Greybus connection, initializes locks/list, and adds the cdev+device. Incoming `GB_RAW_TYPE_SEND` requests validate payload shape and queue data unless packet or total queue limits are exceeded. Userspace writes copy data into a Greybus send request under a disconnect read lock. Reads return exactly one queued message, failing with `-ENOSPC` if the user buffer is too small. Disconnect removes the cdev, marks disconnected under write lock, disables/destroys the connection, drains queued packets, and drops the device reference.

## Dependencies
- Linux cdev/device/class, IDA, list, mutex, rwsem, user-copy, and Greybus APIs.
- Greybus Raw protocol structures from `<linux/greybus.h>`.

## Integration Points
- Registers as Greybus driver `raw` for `GREYBUS_CLASS_RAW`.
- Creates devices named `gb!raw%d` in class `gb_raw`.
- Uses bundle driver data to find `gb_raw` from the request handler.

## Risks
- Reads are nonblocking in behavior: empty queue returns 0 rather than waiting.
- Queue overflow drops new incoming packets and logs an error.
- `raw_open()` does not take an object reference; lifetime safety depends on cdev/device removal and disconnect locking around writes.
- Each read requires a buffer large enough for the complete message.

## Test/Build Signals
- Build requires cdev and Greybus raw protocol definitions.
- Runtime tests should cover write size limits, read exact-message behavior, empty reads, queue overflow, malformed incoming requests, disconnect racing with writes, and minor cleanup.
