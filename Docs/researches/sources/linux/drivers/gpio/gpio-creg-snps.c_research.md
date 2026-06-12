# Research: sources/linux/drivers/gpio/gpio-creg-snps.c

## Purpose
Built-in Synopsys CREG GPIO driver for GPIO-like control bits packed into a single 32-bit control register. It supports output-only lines with layout-specific on/off encodings.

## Important APIs and Data Structures
`struct creg_layout` defines `ngpio`, per-line shift padding, on/off values, and bits-per-GPIO. `struct creg_gpio` stores the gpiochip, register base, spinlock, and layout. Two layouts are provided for `snps,creg-gpio-axs10x` and `snps,creg-gpio-hsdk`.

## Control Flow
Probe maps the single MMIO register, gets match-data layout, reads required `ngpios`, validates field widths and total register length, then registers an output-only gpiochip. `creg_gpio_set()` computes the packed field offset by accumulating prior shifts and widths, updates the field under spinlock, and writes the full 32-bit register. `direction_output` delegates to set.

## Dependencies
Depends on OF match data, platform MMIO, GPIO core, and spinlock protection. The driver is registered with `builtin_platform_driver()`.

## Integration Points
GPIO consumers can only drive output values; there is no get or direction-input callback. Device tree provides compatible and `ngpios`.

## Risks
Because multiple logical GPIOs share one register, layout validation is essential. A bad layout can make fields overlap or exceed 32 bits. The offset calculation is subtle because each field includes both its own shift padding and preceding fields' widths. No input or readback support exists.

## Test and Build Signals
Build signal is built-in platform driver compilation. Runtime validation should include layout validation failures, output writes for first and last lines, and register field preservation across adjacent logical GPIO updates.
