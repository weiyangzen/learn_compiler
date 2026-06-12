# Research: sources/linux/drivers/char/scx200_gpio.c

## Purpose
Implements a char-device GPIO driver for NatSemi/AMD SCx200 hardware, exposing up to 32 pins as device minors and delegating user-facing reads/writes to the common `nsc_gpio.c` helpers.

## Important APIs/Data Structures
- `scx200_gpio_ops`: exported backend describing chip-specific configure/get/set/change/current callbacks plus `nsc_gpio_dump`.
- `scx200_gpio_open()`: validates the requested minor and stashes `scx200_gpio_ops` in `file->private_data`.
- `scx200_gpio_fileops`: wire shared read/write helpers to the driver.
- `scx200_gpio_cdev`: single `cdev` covering all minors.

## Control Flow
- `scx200_gpio_init()` verifies hardware presence with `scx200_gpio_present()`, creates a platform device for logging, sets `scx200_gpio_ops.dev`, allocates or reserves a major/minor range, and attaches the `cdev`.
- Each open validates `minor < MAX_PINS` and returns a nonseekable file.
- Reads and writes flow through `nsc_gpio_read()` and `nsc_gpio_write()`, which call the backend operations.
- Cleanup removes the `cdev`, unregisters the char range, and unregisters the platform device.

## Dependencies
- Depends on chip-specific helpers from `linux/scx200_gpio.h` and the common interface from `linux/nsc_gpio.h`.
- Uses platform device APIs for logging support and ordinary char-device registration for the user ABI.

## Integration Points
- Exports `scx200_gpio_ops` for other in-kernel users.
- Shares the same text command ABI and debug-dump behavior as `pc8736x_gpio.c` through `nsc_gpio.c`.

## Risks
- Like the other GPIO driver, this exposes direct pin control to userspace and is easy to misuse.
- There is no per-pin locking in this file; concurrency assumptions live in the lower-level SCx200 helpers.
- `cdev_add()` return status is not checked, so partial initialization failures could be harder to diagnose.

## Test/Build Signals
- Registered by `module_init(scx200_gpio_init)`.
- `major` module parameter allows fixed-major deployment.
- No dedicated tests are present; successful hardware detection is the key runtime gate.
