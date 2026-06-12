# Research: sources/linux/drivers/gpio/gpio-ich.c

## Purpose
This driver exposes GPIO lines on Intel ICH6-10, Intel 5/6 series, Intel 3100, and Avoton/Rangeley LPC bridge GPIO blocks. It is a platform child of the LPC ICH MFD layer and handles chipset-specific register layouts and quirks.

## Important APIs/Data Structures
`struct ichx_desc` describes per-chipset GPIO count, register tables, register lengths, blink support, GPE0 dependency, ignored USE_SEL bits, request/get overrides, and output-level caching. `ichx_priv` is a global state container for the gpiochip, I/O resources, descriptor, lock, and output cache. Core functions are `ichx_write_bit`, `ichx_read_bit`, direction/get/set/request helpers, and `ichx_gpio_probe`.

## Control Flow
Probe reads `struct lpc_ich_info` platform data, selects the descriptor by `gpio_version`, requests the enabled I/O register regions, optionally claims the ACPI/GPE0 region for ICH6-style inputs, initializes the gpiochip callbacks, and registers it. GPIO operations compute register bank and bit from absolute GPIO number, then protect port I/O with a spinlock.

## Dependencies
It depends on `linux/mfd/lpc_ich.h`, x86-style port I/O (`inl/outl` through resource offsets), platform resources, module parameters, and gpiolib.

## Integration Points
The platform device name is `gpio_ich`, produced by the LPC ICH MFD driver. A `gpiobase` module parameter can force a legacy GPIO base. Descriptor-specific hooks adapt ICH6 and Intel 3100 quirks while sharing common gpiolib callbacks.

## Risks
The implementation uses a single global `ichx_priv`, so it assumes one active controller. Many pins are not true GPIOs or are input/output-only, and this is detected by write-verify behavior or USE_SEL bits. Avoton uses an output-level cache because output reads are unreliable.

## Test/Build Signals
Build signals are module registration and dependency on LPC ICH platform data. Runtime validation should cover each descriptor family, region conflict handling, GPE0 absence behavior, USE_SEL quirk paths, blink disable on outputs, and dynamic versus forced gpio base registration.
