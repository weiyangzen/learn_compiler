# Research: sources/linux/drivers/gpio/gpio-spear-spics.c

## Purpose
`gpio-spear-spics.c` provides a gpiolib abstraction for SPEAr SoC PL022 SPI chip-select lines controlled through system registers outside the SPI controller's address space.

## Important APIs/data structures
`struct spear_spics` stores the MMIO base, register offset and bitfield descriptions from device tree, a use count, the last selected chip-select offset, and a gpiochip. The driver exposes four output-only GPIOs corresponding to possible PL022 chip-selects.

## Control flow
Subsys init registers the platform driver. Probe maps the MMIO resource, reads required DT properties describing the peripheral config register and bitfields, fills the gpiochip, sets `last_off = -1`, and registers it. Request increments `use_count`; the first user enables software control and sets chip-select inactive/high. Free decrements `use_count`; the last user disables software control. Set selects the target chip-select field if it changed since the previous call, writes the requested value bit, and updates the peripheral config register.

## Dependencies
The driver depends on platform MMIO resources, OF properties, gpiolib, relaxed MMIO accessors, and early subsystem initialization.

## Integration points
The OF compatible is `st,spear-spics-gpio`. SPI controller descriptions can reference these GPIOs as chip selects, while this driver manipulates SoC system registers instead of SPI-local registers.

## Risks
All required DT bitfield properties must be correct; otherwise the driver can modify unrelated system-register bits. There is no locking around `use_count`, `last_off`, or register read-modify-write, so concurrent consumers could race. The gpiochip only supports output direction and set; input operations are absent by design. Use-count underflow would disable software control incorrectly if free calls become unbalanced.

## Test/build signals
Build coverage requires OF and platform GPIO support. Runtime checks include successful DT property parsing, four-line GPIO registration, first request enabling software control, final free disabling it, chip-select field updates when offsets change, output value changes, and failure on missing DT data.
