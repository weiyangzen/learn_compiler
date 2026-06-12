# Research: sources/linux/include/linux/scx200_gpio.h

## Purpose
This header exposes direct GPIO helpers for National Semiconductor SCx200 hardware. It wraps register-bank selection, shadow output state, and inline I/O operations for reading and driving GPIO pins.

## Important APIs/Data Structures
The main declaration is `scx200_gpio_configure(unsigned index, u32 set, u32 clear)`. Exported state includes `scx200_gpio_base`, `scx200_gpio_shadow[2]`, and `scx200_gpio_ops`. Inline helpers are `scx200_gpio_present()`, `scx200_gpio_get()`, `scx200_gpio_current()`, `scx200_gpio_set_high()`, `scx200_gpio_set_low()`, `scx200_gpio_set()`, and `scx200_gpio_change()`.

## Control Flow
Callers check `scx200_gpio_present()` before using GPIOs. Each inline helper derives a bank from `index >> 5`, maps that to an I/O address using `scx200_gpio_base + 0x10 * bank`, masks the pin index to 0-31, then reads input state or mutates the per-bank shadow word and writes it out with `outsl`.

## Dependencies
The file assumes definitions for `u32`, bit operations, I/O helpers such as `inl()`, and `struct nsc_gpio_ops` from surrounding driver includes. It relies on the SCx200 GPIO hardware layout.

## Integration Points
It connects SCx200 GPIO users and the NSC GPIO operations layer to the underlying hardware registers. The shadow array is the software source of truth for output drive state.

## Risks
The inline helpers mutate shared shadow state without local locking, so callers must provide any required serialization. The macros intentionally rewrite `index` locally; misuse outside the expected inline pattern would be fragile. Direct port I/O is hardware-specific and unsafe on non-present devices.

## Test/Build Signals
Build coverage requires the platform driver context that supplies missing types and I/O primitives. Runtime signals include correct pin readback, no mismatch between `scx200_gpio_current()` and driven state, and stable behavior under concurrent GPIO users.
