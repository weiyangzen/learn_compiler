# Research: sources/linux/include/linux/gnss.h

## Purpose
This header defines the GNSS receiver character-device framework interface. It lets GNSS hardware drivers allocate, register, feed, and deregister GNSS devices while exposing raw receiver data to userspace.

## Important APIs/Data Structures
Core structures are `struct gnss_operations` and `struct gnss_device`. `enum gnss_type` identifies supported protocol families such as NMEA, SiRF, UBX, and MTK. Public APIs include `gnss_allocate_device()`, `gnss_put_device()`, `gnss_register_device()`, `gnss_deregister_device()`, `gnss_insert_raw()`, `gnss_set_drvdata()`, and `gnss_get_drvdata()`.

## Control Flow
A driver allocates a GNSS device under a parent, fills type and operations, registers it, and uses `gnss_insert_raw()` to push received bytes into the read FIFO. Userspace opens the character device, which drives optional `open` and `close` callbacks, reads buffered data through wait queues, and may write raw commands through `write_raw`.

## Dependencies
The header depends on character devices, device core, kfifo buffering, mutexes, read-write semaphores, wait queues, and kernel types.

## Integration Points
GNSS receiver drivers integrate with the kernel device model and userspace character-device access through this interface. Driver-private state is stored through the embedded device's drvdata.

## Risks
Read and write paths have separate mutexes plus an rwsem protecting operations and disconnect state, so drivers must respect lifecycle ordering. FIFO overflow, disconnected devices, and partial raw writes need careful handling in implementation code.

## Test/Build Signals
Build signals include GNSS framework and character-device support. Runtime signals include successful registration, open/close callback balance, raw data insertion and wakeup, user reads from the FIFO, write callback behavior, and safe deregistration while file descriptors exist.
