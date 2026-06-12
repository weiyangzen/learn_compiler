# Research: sources/linux/drivers/input/misc/ideapad_slidebar.c

## Purpose

This driver supports the slidebar found on selected Lenovo IdeaPad laptops. It filters keyboard-controller scancodes, reads slidebar position from fixed I/O ports, reports touch and X position through input, and exposes a sysfs attribute to read or write slidebar LED/input mode.

## Important APIs/Data Structures

The driver uses global state: `slidebar_input_dev`, `slidebar_platform_dev`, and `io_lock`. Hardware access is through fixed ports starting at `IDEAPAD_BASE` (`0xff29`) using `outb()` and `inb()`. It installs an i8042 filter with `i8042_install_filter()` and removes it with `i8042_remove_filter()`.

`slidebar_mode` is exposed through a device attribute. DMI matching is used to restrict supported systems unless module parameter `force=true` is supplied.

## Control Flow

Module init checks DMI unless forced, allocates a platform device, attaches the sysfs group, adds the device, and probes the platform driver. Probe requests the three I/O ports, allocates and configures an input device with `BTN_TOUCH` and `ABS_X`, installs the i8042 filter, and registers input.

The filter ignores AUX data, consumes `0xe0` extended prefixes, and handles `e03b` move and `e0bb` release scancodes. On press/move it reports `BTN_TOUCH` down and reads the current position via `slidebar_pos_get()`; on release it reports `BTN_TOUCH` up. Unknown extended sequences replay the prefix through `serio_interrupt()` and let normal processing continue.

Remove unregisters the i8042 filter, unregisters input, and releases I/O ports. Module exit unregisters the platform device and driver.

## Dependencies

The driver depends on x86-style I/O port access, i8042 filter support, serio, DMI matching, platform devices, sysfs attributes, and the input subsystem.

## Integration Points

Supported DMI entries are Lenovo IdeaPad Y550 and Y550P. The sysfs attribute is `slidebar_mode` on the platform device. Userspace sees an input device named `IdeaPad Slidebar` with `BTN_TOUCH` and absolute X range 0 to 255.

## Risks

The driver uses fixed I/O ports and global state, so it is intentionally limited to known DMI systems. The static `extended` flag in the filter is shared across invocations. Incorrect filter handling can interfere with keyboard scancode processing. The sysfs mode byte is loosely documented and may affect LED or interrupt behavior in hardware-specific ways.

## Test/Build Signals

Build requires i8042 and DMI support. Runtime validation should check DMI gating or `force`, successful I/O region request, filter installation, input movement/release events, sysfs mode read/write, and no keyboard regressions from filtered scancodes.
