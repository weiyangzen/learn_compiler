# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-abx500.h

## Purpose

This header defines the shared data model used by the ABx500 common pinctrl/GPIO driver and the AB8500/AB8505 chip data files. It describes mux functions, pin groups, alternate-function register encodings, GPIO IRQ clusters, GPIO pin ranges, and the per-SoC data bundle returned to the common probe.

## Important APIs/data structures

- Package IDs `PINCTRL_AB8500` and `PINCTRL_AB8505` are used as OF match data by the common driver.
- `enum abx500_pin_func` defines `ABX500_DEFAULT`, `ABX500_ALT_A`, `ABX500_ALT_B`, and `ABX500_ALT_C`.
- `enum abx500_gpio_pull_updown` and `enum abx500_gpio_vinsel` define GPIO electrical configuration values.
- `struct abx500_function` maps a function name to valid group names.
- `struct abx500_pingroup` maps a group name to pins and the altsetting used for that group.
- `struct alternate_functions` describes GPIOSEL and ALTFUN bits plus per-mode encoding values for one pin.
- `struct abx500_gpio_irq_cluster` maps discontiguous GPIO ranges to parent IRQ bases.
- `struct abx500_pinrange` maps GPIO offsets to pin ranges and the altfunc needed to enable GPIO.
- `struct abx500_pinctrl_soc_data` collects all per-chip arrays and IRQ offset metadata.

## Control flow

Chip data files fill these structures statically and implement `abx500_pinctrl_ab8500_init()` or `abx500_pinctrl_ab8505_init()` to return a `struct abx500_pinctrl_soc_data *`. If the corresponding Kconfig symbol is disabled, this header provides an empty inline stub, so the common probe can compile but will receive no SoC data for that chip.

## Dependencies

The header depends on Linux types and forward-declares `struct pinctrl_pin_desc`. It is shared by the common driver and chip data files, and its function declarations are controlled by `CONFIG_PINCTRL_AB8500` and `CONFIG_PINCTRL_AB8505`.

## Integration points

`pinctrl-abx500.c` consumes every structure defined here. `pinctrl-ab8500.c` and `pinctrl-ab8505.c` produce concrete arrays using the macros `ALTERNATE_FUNCTIONS()`, `GPIO_IRQ_CLUSTER()`, and `ABX500_PINRANGE()`. Kconfig controls whether the init functions are real or stubs.

## Risks

The structures assume one-based ABx500 GPIO numbering while Linux gpiochip offsets are zero-based, so users must be consistent. `UNUSED` is `-1` stored in signed 8-bit fields, and validation must preserve that sentinel. The comments note nonuniform alternate-function encoding across the ABx500 family; data tables must provide exact per-pin values rather than relying on a uniform formula. Disabled chip-data configs silently produce no-op init functions.

## Test/build signals

Build signals include successful compilation with either, both, or neither chip-specific Kconfig symbols enabled. Runtime signals include the common probe receiving non-NULL SoC data for enabled compatibles, correct group/function enumeration, correct GPIO range calculations from `abx500_pinrange`, and correct IRQ mapping from `abx500_gpio_irq_cluster`.
