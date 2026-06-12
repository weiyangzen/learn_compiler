# Research: sources/linux/drivers/gpio/gpio-htc-egpio.c

## Purpose
This legacy platform-data driver supports CPLD-based HTC EGPIO expanders used on several phones. It registers one or more GPIO chips backed by a shared memory-mapped register window and can multiplex child IRQs through a chained parent IRQ.

## Important APIs/Data Structures
`struct egpio_info` stores the shared lock, mapped base, bus/register geometry, IRQ configuration, and a flexible array of `struct egpio_chip`. Each `egpio_chip` holds register start, cached output values, output-direction bitmap, device pointer, and `gpio_chip`. Important callbacks include `egpio_get`, `egpio_set`, direction methods, `egpio_handler`, and suspend/resume PM hooks.

## Control Flow
`egpio_probe` consumes `htc_egpio_platform_data`, maps resource 0, computes bus/register shifts from platform widths, creates each gpiochip from chip descriptors, writes cached initial outputs, and optionally installs a chained IRQ handler. The IRQ handler reads the ack/status register, writes the configured ack value, masks by `irqs_enabled`, and invokes each legacy IRQ number.

## Dependencies
It depends on board platform data from `linux/platform_data/gpio-htc-egpio.h`, platform resources, raw MMIO `readw/writew`, spinlocks, legacy IRQ APIs, and simple PM ops.

## Integration Points
The driver registers through `subsys_initcall` via `platform_driver_probe`, making it available early for board dependencies. It integrates with wakeup handling for the chained IRQ and with multiple gpiochip instances using fixed bases supplied by platform data.

## Risks
It does not use devm GPIO registration for individual chips and ignores the return from `gpiochip_add_data`, so partial registration failure handling is weak. IRQ masking is software-only because the hardware lacks proactive interrupt masks. Correctness depends heavily on platform data width, register, base, and direction fields.

## Test/Build Signals
Build coverage requires legacy platform-data headers and non-DT platform driver support. Runtime signals include early init registration, correct fixed GPIO bases, suspend/resume cache restoration, chained IRQ dispatch, and validation that input-only/output-only restrictions return `-EINVAL` when violated.
