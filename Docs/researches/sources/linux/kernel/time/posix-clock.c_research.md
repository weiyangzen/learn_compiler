# Research: sources/linux/kernel/time/posix-clock.c

## Purpose
`posix-clock.c` supports dynamic POSIX clock devices backed by character devices, such as hardware or PTP clocks. It provides file operations for device access and a `k_clock` implementation that routes `clock_gettime()`, `clock_settime()`, `clock_getres()`, and `clock_adjtime()` through a clock file descriptor encoded as a clock ID.

## Important APIs/Data Structures
`struct posix_clock` owns a `cdev`, device pointer, rwsem, zombie flag, and operation table. `struct posix_clock_context` is per-open file state stored in `file->private_data`. Public APIs are `posix_clock_register()` and `posix_clock_unregister()`. Internal `struct posix_clock_desc` pairs an fd-backed `struct file` with a locked live clock. The file exports `const struct k_clock clock_posix_dynamic`.

## Control Flow
`posix_clock_register()` initializes the rwsem, binds the file operations to the cdev, adds the cdev/device, records owner/device state, and returns registration status. `posix_clock_open()` locks the clock, rejects zombie clocks, allocates a per-open context, calls optional driver open, stores private data, and takes a device reference. Read, poll, and ioctl operations obtain a live clock with `get_posix_clock()`, delegate to optional driver callbacks, then drop the rwsem.

Unregister removes the cdev/device, marks the clock zombie under write lock so future operations fail, then drops the device reference. Dynamic clock operations call `get_clock_desc()`, validate that the fd belongs to this file operation set, take a file reference, lock the clock, check permissions for mutating operations, call the corresponding driver operation, then release both clock and file references.

## Dependencies
The file depends on the Linux device and cdev model, file descriptor references, rwsems, POSIX clock core definitions, syscall time validation, and `posix-timers.h` for `struct k_clock`.

## Integration Points
Device drivers register dynamic clocks with `posix_clock_register()`. Userspace opens the device node and converts the fd into a dynamic clock ID. POSIX clock syscall dispatch reaches `clock_posix_dynamic`, which calls back into the registered driver operations.

## Risks
Lifetime handling is central: file operations must reject zombie clocks while allowing already-open contexts to release safely. `get_clock_desc()` verifies the fd really refers to a posix clock by checking `f_op->open`, which protects syscall paths from arbitrary fds. Write permission checks are required for `clock_settime()` and adjustment modes in `clock_adjtime()`.

## Test/Build Signals
Runtime signals include successful cdev registration, open/read/poll/ioctl delegation, `-ENODEV` after unregister/zombie state, `-EACCES` for write operations on read-only fds, and `-EOPNOTSUPP` when a driver omits a clock operation. Build signals come through dynamic POSIX clock users such as PTP-style drivers.
