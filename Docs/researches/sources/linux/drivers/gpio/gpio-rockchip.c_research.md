# Research: sources/linux/drivers/gpio/gpio-rockchip.c

## Purpose
`gpio-rockchip.c` implements Rockchip GPIO bank support tightly integrated with the Rockchip pinctrl driver. It supports v1 and v2 GPIO register layouts, GPIO direction/data operations, debounce configuration, pin-range registration, and per-bank interrupt domains.

## Important APIs/data structures
The driver uses `struct rockchip_pin_bank` and related Rockchip pinctrl structures from `pinctrl-rockchip.h` as its bank state rather than defining a standalone private struct. Register layouts are captured by `struct rockchip_gpio_regs` instances for v1 and v2. `rockchip_gpiolib_chip` provides the template gpiochip. IRQ handling uses a per-bank `irq_domain`, generic irq chips, and bank fields such as `toggle_edge_mode`, `saved_masks`, `slock`, `clk`, and `db_clk`.

## Control flow
Probe obtains the parent pinctrl device, finds the matching bank by OF alias or fallback counter, maps bank registers, parses IRQ and clocks, identifies v1/v2 hardware by version register, then registers gpiolib and interrupts. GPIO direction and set operations use register helpers that account for v2 write-mask halfword semantics. Interrupt registration creates a linear domain, allocates generic chips, initializes mask/eoi/en registers, and installs a chained parent handler. IRQ type setup forces the line to input, selects edge/level and polarity, and handles both-edge either with v2 hardware support or v1 software polarity toggling during demux.

## Dependencies
This file depends on Rockchip pinctrl internals, OF address/IRQ parsing, clocks, MMIO, gpiolib, irqdomain generic chips, raw spinlocks, and pinconf-generic debounce configuration.

## Integration points
OF compatibles are `rockchip,gpio-bank` and `rockchip,rk3188-gpio-bank0`. The driver must coordinate with the parent pinctrl device for bank metadata, pin ranges, deferred pin configs, and pin ownership. It registers early through `postcore_initcall()` rather than `module_platform_driver()`.

## Risks
The driver assumes parent pinctrl bank data is present and synchronized with GPIO bank aliases. Version detection requires the clock to be enabled and errors out on unsupported IDs. v2 register writes have special split-register semantics; using normal writes would corrupt configuration. Both-edge emulation on v1 depends on sampling current pin state and toggling polarity without racing edge transitions. Debounce clock enable/disable is per-line-facing but uses a shared clock and divisor register.

## Test/build signals
Build signals include Rockchip pinctrl headers and GPIO driver initialization order. Runtime signals include probe logs for each bank, correct v1/v2 version detection, GPIO get/set/direction tests, pin range registration with and without `gpio-ranges`, IRQ tests for all trigger types including both-edge, suspend/resume mask restore, deferred pin config replay, and debounce configuration error handling.
