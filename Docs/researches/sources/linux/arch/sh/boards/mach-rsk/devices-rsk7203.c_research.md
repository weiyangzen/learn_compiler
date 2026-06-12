# Research: sources/linux/arch/sh/boards/mach-rsk/devices-rsk7203.c

## Purpose
This file registers the board devices for `mach-rsk` that vary by CPU or evaluation kit revision. It keeps per-board device tables separate from the common setup file while still using the same platform-device registration model.

## Important APIs/data structures
Important platform devices are `smsc911x_device`, `led_device`, `keys_device`. Resource tables include `smsc911x_resources`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/types.h`, `linux/platform_device.h`, `linux/interrupt.h`, `linux/smsc911x.h`, `linux/input.h`, `linux/gpio.h`, `linux/gpio_keys.h`, .... It also depends on kernel services reached through `platform_add_devices`, `device_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `rsk7203_devices_setup`; device registration reaches `smsc911x_device`, `led_device`, `keys_device`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Because most symbols are static board glue, automated coverage is usually thin and runtime validation depends on the specific board revision being available.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `rsk7203_devices_setup`; expected devices should register, notably `smsc911x_device`, `led_device`, `keys_device`.
