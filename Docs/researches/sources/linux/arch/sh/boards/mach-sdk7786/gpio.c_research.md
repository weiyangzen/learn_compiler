# Research: sources/linux/arch/sh/boards/mach-sdk7786/gpio.c

## Purpose
This file exposes board FPGA input pins through gpiolib. It wraps a narrow hardware register view in a standard `gpio_chip` so higher layers can consume the lines without custom accessors.

## Important APIs/data structures
Key functions include `usrgpir_gpio_direction_input`, `usrgpir_gpio_get`. Notable kernel-facing APIs used here are `device_initcall`, `gpiochip_add_data`.

## Control flow
This file follows a narrow subsystem-driven flow: initialization registers the hook or device, then later subsystem callbacks perform focused MMIO or GPIO work in response to userspace, driver probes, or hardware events.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/interrupt.h`, `linux/gpio/driver.h`, `linux/irq.h`, `linux/kernel.h`, `linux/spinlock.h`, `linux/io.h`, `mach/fpga.h`. It also depends on kernel services reached through `device_initcall`, `gpiochip_add_data`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `usrgpir_gpio_setup`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Because most symbols are static board glue, automated coverage is usually thin and runtime validation depends on the specific board revision being available.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `usrgpir_gpio_setup`; the GPIO chip should appear in gpiolib.
