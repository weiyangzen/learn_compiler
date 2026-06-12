# Research: sources/linux/drivers/gpio/gpiolib.h

## Purpose

`gpiolib.h` is the internal header for the Linux GPIO library implementation. It defines the private runtime objects used by `gpiolib.c` and adjacent GPIO subsystems, and it declares the internal helper APIs that bridge GPIO chips, GPIO descriptors, firmware lookup, GPIO character devices, IRQ support, hogging, and pin configuration.

## Important APIs/Data Structures

The central data structure is `struct gpio_device`, the long-lived state container behind a registered `struct gpio_chip`. It owns the embedded `struct device`, character device, descriptor array, optional valid-line mask, SRCU domains, line-state notifier, device notifier, per-chip data, base number, label, owner, and optional pinctrl ranges.

`struct gpio_desc` models one GPIO line. Its `flags` bitfield stores request state, direction, sysfs/export state, active-low behavior, open-drain/source behavior, IRQ state, hog state, persistence, bias, edge-event configuration, timestamp clock, and shared-line proxy state. Its label is RCU-managed through `struct gpio_desc_label`.

`struct gpio_array` caches array-request metadata for the fast path used by multi-GPIO get/set calls. It records the descriptor array, parent `gpio_device`, get/set masks, and an invert mask for active-low lines.

The header also provides `DEFINE_CLASS(gpio_chip_guard, ...)`, a cleanup-based SRCU guard that obtains the currently live `gpio_chip` from a descriptor's `gpio_device`, plus logging macros such as `gpiod_err()` and `gpiochip_warn()`.

## Control Flow

The header does not execute control flow itself, but it shapes it. Code paths using a descriptor enter through `gpio_chip_guard`, dereference the chip under `gdev->srcu`, then call chip callbacks only while the guard is live. Label reads use `desc_srcu`, and GPIO array operations rely on the cached masks in `struct gpio_array` to decide whether a whole chip can be accessed through bulk callbacks.

## Dependencies

It depends on core kernel device, character-device, notifier, SRCU, spinlock, string, module, workqueue, and GPIO consumer/driver headers. Several fields are conditional on `CONFIG_PINCTRL`, `CONFIG_OF_DYNAMIC`, and `CONFIG_GPIO_CDEV`.

## Integration Points

This header is consumed by `gpiolib.c` and companion implementation files such as ACPI, OF, software-node, sysfs, character-device, and shared-GPIO support. Externally visible integration is indirect: public GPIO consumer/chip APIs call into implementation functions declared here.

## Risks

The header encodes concurrency contracts through SRCU and RCU-managed labels; call sites that bypass the guard macros risk dereferencing a removed chip or stale label. The descriptor flags are a dense shared contract, so changing bit meanings or reset behavior can break IRQ, cdev, sysfs, hog, and consumer semantics simultaneously. `struct gpio_device` can outlive the underlying chip, so all users must tolerate `gdev->chip == NULL`.

## Test/Build Signals

Build coverage comes from GPIO core and any configuration that enables gpiolib. Conditional fields require builds with `CONFIG_PINCTRL`, `CONFIG_OF_DYNAMIC`, and `CONFIG_GPIO_CDEV` to exercise all layout-sensitive branches. Runtime signals include GPIO descriptor request/free paths, cdev line-state notifications, debugfs GPIO dumps, and probe/remove of GPIO chips while userspace references remain open.
