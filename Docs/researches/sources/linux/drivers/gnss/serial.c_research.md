# Research: sources/linux/drivers/gnss/serial.c

## Purpose
- Provides the generic serdev transport helper for UART-attached GNSS receivers.
- Converts serdev receive/write callbacks into the GNSS core read/write ABI and centralizes basic runtime PM handling.

## Important APIs/Data Structures
- `struct gnss_serial` links a `serdev_device`, `gnss_device`, configured baud rate, optional power ops, and driver-private storage.
- Exported helpers are `gnss_serial_allocate()`, `gnss_serial_free()`, `gnss_serial_register()`, `gnss_serial_deregister()`, and `gnss_serial_pm_ops`.
- `gnss_serial_gnss_ops` implements core GNSS open, close, and raw write callbacks.
- `gnss_serial_serdev_ops` forwards received bytes to `gnss_insert_raw()`.

## Control Flow
- Allocation creates helper state, allocates a GNSS core device, sets client ops on the serdev, parses `current-speed`, and stores driver data.
- Registration enables runtime PM or powers the device active on non-PM builds, then registers with the GNSS core.
- Open opens the serdev, configures baud and no flow control, and resumes runtime PM.
- Receive callback inserts raw bytes into the GNSS FIFO; write sends bytes synchronously and waits until sent.
- Deregistration unregisters from GNSS and disables runtime PM or powers off the receiver.

## Dependencies
- Depends on serdev, PM/runtime PM, OF property parsing, GNSS core, and local `serial.h`.
- Vendor drivers provide optional `set_power()` callbacks through `struct gnss_serial_ops`.

## Integration Points
- Used by MTK and UBX serial drivers in this subset.
- Presents a reusable transport layer so vendor files focus on regulators/GPIOs and protocol type.

## Risks
- Device-tree parsing uses a default speed of 4800 if `current-speed` is missing.
- `write_raw()` assumes serdev can synchronously accept the full requested chunk; partial writes are treated as errors.
- Runtime PM and open/close ordering must keep the UART open while power transitions are active.

## Test/Build Signals
- Build success confirms exported helper signatures match serial vendor users.
- Runtime signals include correct baud programming, data arriving through `/dev/gnssN`, successful synchronous writes, and expected regulator callbacks during runtime suspend/resume.
