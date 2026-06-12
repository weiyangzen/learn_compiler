# Research: sources/linux/drivers/gnss/core.c

## Purpose
- Implements the GNSS receiver core character-device interface.
- Provides common device allocation, registration, read/write FIFOs, poll support, sysfs type reporting, and raw-data insertion for transport drivers.

## Important APIs/Data Structures
- `struct gnss_device` is allocated by `gnss_allocate_device()` and registered with `gnss_register_device()`.
- The core maintains per-device open count, `rwsem`, read/write mutexes, `kfifo` read buffer, wait queue, and optional write buffer.
- Exported functions include `gnss_allocate_device()`, `gnss_put_device()`, `gnss_register_device()`, `gnss_deregister_device()`, and `gnss_insert_raw()`.
- File operations are `gnss_open()`, `gnss_release()`, `gnss_read()`, `gnss_write()`, and `gnss_poll()`.

## Control Flow
- Module init allocates a 16-minor char-device range and creates class `gnss` with type sysfs attributes and uevent data.
- Drivers allocate a GNSS device, assign `ops` and `type`, then register it with the core.
- Open calls the transport `ops->open()` on the first opener; release calls `ops->close()` on the last closer and resets the read FIFO.
- Transport drivers call `gnss_insert_raw()` to push received bytes into the FIFO and wake readers.
- Deregistration marks the device disconnected, wakes readers, closes active transports, deletes the cdev, and leaves final free to device lifetime.

## Dependencies
- Depends on Linux cdev, class, IDA, kfifo, waitqueue, poll, uaccess, and the public `<linux/gnss.h>` API.
- Requires transport drivers to provide open/close callbacks and optional `write_raw()`.

## Integration Points
- Serial and USB GNSS drivers expose their hardware through this common `/dev/gnssN` ABI.
- Sysfs `type` and `GNSS_TYPE` uevent data advertise NMEA, SiRF, UBX, or MTK protocol types.
- Writes are only enabled when a transport provides `write_raw()`.

## Risks
- `gnss_insert_raw()` assumes caller serialization and can drop data when the FIFO is full.
- Write path ignores `O_NONBLOCK` because `write_raw()` is synchronous.
- Disconnect and open/release paths rely on `rwsem` and flags to prevent transport callbacks after teardown.

## Test/Build Signals
- Build success validates the exported GNSS core API.
- Runtime signals include `/dev/gnssN`, sysfs `type`, readable poll events, EOF/EPOLLHUP on disconnect, correct `-EAGAIN` for nonblocking empty reads, and write rejection when no transport write hook exists.
