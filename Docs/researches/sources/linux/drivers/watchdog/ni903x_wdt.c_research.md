# Research: sources/linux/drivers/watchdog/ni903x_wdt.c

## Purpose
This file implements an ACPI-discovered watchdog-core driver for National Instruments NI 903x hardware. It programs an I/O-port watchdog with a three-byte seed counter, supports time-left capture, and switches the device from boot mode to user mode after registration.

## Important APIs/data structures
`struct ni903x_wdt` stores the device pointer, I/O base, and embedded watchdog device. Register definitions cover control, seed, counter, and bit flags such as `NIWD_CONTROL_PET`, `NIWD_CONTROL_RESET`, and `NIWD_CONTROL_MODE`. `ni903x_wdd_ops` provides start, stop, ping, set-timeout, and get-timeleft.

## Control flow
Probe allocates state, walks ACPI `_CRS` resources to find one I/O region of at least eight bytes, initializes watchdog bounds and nowayout, registers the watchdog, then writes control bits to enter user mode. Start resets the device, enables processor reset, writes the seed count derived from seconds and `NIWD_PERIOD_NS`, and pets the watchdog. Ping sets the pet bit. Stop writes reset-only control. Time-left captures the counter, reads three counter bytes, and converts ticks back to seconds.

## Dependencies
The driver depends on ACPI platform enumeration with ID `NIC775C`, I/O port accessors, ACPI resource walking, devm region reservation, module parameters, and watchdog core.

## Integration points
ACPI resources are the only hardware discovery path. Userspace sees a standard watchdog device with timeout range 1..515 seconds. The driver uses `watchdog_register_device()` and an explicit remove path rather than devm watchdog registration.

## Risks
The ACPI resource walker ignores all non-I/O resources, so malformed firmware with multiple I/O resources or too-small windows fails probe. Time conversion uses integer `timeout * (1000000000 / NIWD_PERIOD_NS)` and loses precision. Remove stops the watchdog even if nowayout policy would normally discourage stopping after start.

## Test/build signals
Build signals include ACPI and watchdog-core dependencies. Runtime signals include `_CRS` walking success, reserved I/O region, watchdog registration, user-mode transition write, accurate get-timeleft values, and removal stopping and unregistering cleanly.
