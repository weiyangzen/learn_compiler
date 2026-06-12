# Research: sources/linux/drivers/gpio/gpio-reg.c

## Purpose
`gpio-reg.c` is a small helper library for exposing a single fixed-direction register as a GPIO chip. It is intended for simple register blocks where each line is permanently input or output and the whole register is at most 32 bits.

## Important APIs/data structures
`struct gpio_reg` wraps a `gpio_chip`, spinlock, fixed direction bitmask, cached output value, MMIO register pointer, optional IRQ domain, and optional IRQ mapping array. Public APIs are `gpio_reg_init()` for registration and `gpio_reg_resume()` for restoring cached output state. Direction bits use `1 = input`; output lines use the cached `out` value because output state is not assumed readable from hardware.

## Control flow
`gpio_reg_init()` allocates state with devres or plain allocation depending on whether a device is supplied, initializes gpiochip callbacks, stores configuration, and registers the chip with gpiolib. Direction callbacks enforce the fixed direction mask. Setting a line updates the cached output word under a spinlock and writes the whole register. Input reads double-read the register to handle latching hardware; output reads return the cached value. `set_multiple()` updates all requested output bits in the cached word and writes it back. `to_irq()` optionally maps per-line IRQ values through a supplied IRQ domain.

## Dependencies
The helper depends on gpiolib, MMIO accessors, irqdomain lookup, bit operations, and spinlocks. It is not a platform driver and has no module registration in this file.

## Integration points
Other drivers call `gpio_reg_init()` with register address, line count, fixed directions, default output value, optional names, and optional IRQ mapping. Managed and unmanaged allocation modes are both supported through the `dev` argument.

## Risks
The helper assumes a single 32-bit register and fixed directions; it rejects direction changes that violate the mask but cannot validate hardware layout. Whole-register writes can affect all output lines, so callers must provide a correct default output cache. The unmanaged allocation path registers with `gpiochip_add_data()` but this file does not expose an explicit cleanup helper beyond normal gpiochip removal by the caller. Input double-read is hardware-specific and may be unnecessary or surprising on some devices.

## Test/build signals
Build signals are exported-symbol consumers compiling against `linux/gpio/gpio-reg.h`. Runtime validation should include fixed input/output enforcement, set/get and set_multiple behavior, output restoration through `gpio_reg_resume()`, and optional `to_irq()` mapping with both Linux IRQ numbers and domain hardware IRQs.
