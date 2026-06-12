# Research: sources/linux/drivers/char/pc8736x_gpio.c

## Purpose
Provides a char-device GPIO driver for PC8736x/PC87366 Super I/O hardware, exposing 32 GPIO pins as minors and reusing the shared text command ABI from `nsc_gpio.c`.

## Important APIs/Data Structures
- Super I/O helpers: `superio_inb()`, `superio_outb()`, `device_select()`, `select_pin()`.
- `pc8736x_gpio_configure()` / `_fn()`: pin configuration register access under `pc8736x_gpio_config_lock`.
- `pc8736x_gpio_get()`, `pc8736x_gpio_set()`, `pc8736x_gpio_current()`, `pc8736x_gpio_change()`: runtime GPIO operations.
- `pc8736x_gpio_ops`: backend passed to shared `nsc_gpio_*` helpers.
- `pc8736x_gpio_shadow[4]`: cached output-state shadow used by `gpio_current()`.

## Control Flow
- `pc8736x_gpio_init()` allocates a platform device for logging, validates Super I/O presence at `0x2e` or `0x4e`, checks that the chip and GPIO logical device are enabled, reads the runtime GPIO base, reserves the I/O region, allocates a char-dev range, initializes the output shadow, and installs one `cdev` over 32 minors.
- Opens validate the minor and store `pc8736x_gpio_ops` in `file->private_data`.
- Reads and writes go through the exported common helpers in `nsc_gpio.c`.
- Cleanup removes the `cdev`, unregisters the chrdev region, releases I/O ports, and unregisters the platform device.

## Dependencies
- Depends on `nsc_gpio.c` for VFS behavior and on Super I/O configuration registers for discovery.
- Uses I/O ports, `request_region`, `platform_device_alloc`, and char-device core APIs.

## Integration Points
- Reuses the shared NatSemi GPIO user ABI from `nsc_gpio_write()` / `nsc_gpio_read()`.
- Integrates with the device core only for logging and device ownership; the actual user ABI is a manually allocated char-device range.

## Risks
- Uses low-level Super I/O register poking, so wrong detection or wrong register sequencing can disturb unrelated functions on the chip.
- `cdev_add()` return value is ignored, which can hide registration failures after resources are already allocated.
- The output shadow is only initialized from output registers and updated on writes, so external hardware changes are not reflected there.

## Test/Build Signals
- Registered by `module_init(pc8736x_gpio_init)`.
- Exposes a `major` module parameter for fixed major assignment.
- No dedicated tests are present; successful I/O-region reservation and device detection are the main runtime signals.
