# Research: sources/linux/drivers/remoteproc/remoteproc_cdev.c

## Purpose
`remoteproc_cdev.c` provides the character-device user interface for remoteproc instances. It lets users write simple commands to start, stop, or detach a remote processor and provides ioctls controlling shutdown-on-release behavior.

## Important APIs/Data Structures
The file defines `NUM_RPROC_DEVICES`, a global `rproc_major`, and `rproc_fops` with `.write`, `.unlocked_ioctl`, `.compat_ioctl`, and `.release`. Public functions are `rproc_char_device_add()`, `rproc_char_device_remove()`, and `rproc_init_cdev()`. It operates directly on `struct rproc` fields `cdev`, `dev.devt`, `index`, `name`, `state`, and `cdev_put_on_release`.

## Control Flow
`rproc_init_cdev()` reserves a 64-minor character-device region named `"remoteproc"`. For each remoteproc, `rproc_char_device_add()` initializes and adds a `cdev` under the remoteproc device kobject using the remoteproc index as minor. Users write `"start"`, `"stop"`, or `"detach"` to invoke `rproc_boot()`, `rproc_shutdown()`, or `rproc_detach()`. Ioctls get or set `rproc->cdev_put_on_release`. On file release, if shutdown-on-release is enabled, a running remote is shut down and an attached remote is detached.

## Dependencies
The file depends on Linux cdev/fs/uaccess/compat APIs, the remoteproc public API, `remoteproc_internal.h`, and the UAPI header `uapi/linux/remoteproc_cdev.h` for ioctl numbers.

## Integration Points
Remoteproc core calls these helpers when exposing each remoteproc device. The character device shares the same parent kobject as the remoteproc device and delegates all behavior to remoteproc core functions rather than implementing hardware-specific logic.

## Risks
Command parsing compares the provided length against command strings with `strncmp()`, so partial writes like `"sta"` can match `"start"` because only `len` bytes are compared. The fixed 10-byte command buffer rejects longer writes but accepts strings with trailing newline only when length comparison still matches the target prefix semantics. `rproc_init_cdev()` logs allocation failure but returns void, so later add paths depend on `rproc_major` being valid. Shutdown-on-release can surprise clients sharing a device if the flag is set globally on the rproc object.

## Test/Build Signals
Build should include the UAPI ioctl header and remoteproc core fields. Runtime tests should verify device-node creation, command writes for exact and newline forms, rejection of unknown commands, ioctl set/get with 32-bit compat, release-time shutdown/detach behavior, and handling when char-device region allocation fails.
