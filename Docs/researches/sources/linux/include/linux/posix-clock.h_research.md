# Research: sources/linux/include/linux/posix-clock.h

## Purpose
Defines the dynamic POSIX clock device framework used by hardware clock drivers exposed through character devices.

## Important APIs/data structures
`struct posix_clock_operations` provides clock operations (`clock_adjtime`, `clock_gettime`, `clock_getres`, `clock_settime`) and optional file operations (`ioctl`, `open`, `poll`, `release`, `read`). `struct posix_clock` embeds operations, `cdev`, device pointer, `rwsem`, and zombie state. `struct posix_clock_context` carries clock, file, and driver-private file data. APIs are `posix_clock_register()` and `posix_clock_unregister()`.

## Control flow
Drivers initialize a clock and device, register it, then callbacks are invoked through the clock device layer. Unregister marks the clock inactive while lifetime is held by device references.

## Dependencies
The header depends on cdev, VFS file types, poll, POSIX timer types, and rwsem.

## Integration points
PTP-like hardware clocks, character devices, dynamic clock IDs, file operations, and POSIX time syscalls meet at this interface.

## Risks
Drivers must provide a valid device release method for lifetime cleanup. Callback paths must respect `zombie` protection and module ownership.

## Test/build signals
Build clock drivers using dynamic POSIX clocks. Tests should open/read/poll/ioctl a clock device, adjust/get/set time, unregister while file descriptors are open, and verify release ordering.
