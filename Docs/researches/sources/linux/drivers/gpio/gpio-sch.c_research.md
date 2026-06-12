# Research: sources/linux/drivers/gpio/gpio-sch.c

## Purpose
`gpio-sch.c` implements GPIO support for Intel SCH/iLB-style controllers, including Poulsbo SCH, Tunnel Creek, Centerton, and Quark variants. It exposes core and resume-powered GPIO banks and optional ACPI GPE-backed interrupt support.

## Important APIs/data structures
`struct sch_gpio` stores a gpiochip, mapped I/O registers, spinlock, resume-bank base, ACPI GPE number, and GPE handler callback. Register access helpers calculate the correct core or resume bank offset and bit. The immutable `sch_irqchip` supports edge IRQ ack, mask, unmask, and type configuration.

## Control flow
Probe maps the I/O port resource with `devm_ioport_map()`, selects per-device GPIO count and resume-bank split based on `pdev->id`, enables selected GPIOs on Poulsbo SCH, configures an IRQ-capable gpiochip with no parent IRQ in gpiolib, installs an ACPI GPE handler if possible, and registers the gpiochip. Direction and set operations update GIO or GLV registers under the spinlock. IRQ type sets positive/negative edge enable bits. The GPE handler reads core and resume GTS status, combines pending bits, dispatches each child IRQ through the gpio domain, and returns ACPI handled/reenable flags.

## Dependencies
The driver depends on platform-device IDs derived from Intel PCI IDs, ACPI GPE APIs, I/O port mapping, gpiolib IRQ helpers, and spinlocks.

## Integration points
The platform driver name and module alias are `sch_gpio`. It integrates with ACPI through GPE0E GPIO handling when available. GPIO and IRQ lines are exposed through gpiolib with dynamic base but hardware-specific line counts.

## Risks
Interrupt support is optional; failure to install the GPE handler only logs a warning and leaves GPIOs usable without IRQs. Direction output cannot preset the output level while still input, so the driver documents a possible short low pulse. Device IDs drive register layout and GPIO counts; incorrect IDs break bank offset calculations. ACPI GPE install/remove must be paired through devm cleanup.

## Test/build signals
Build coverage should include ACPI and platform support. Runtime signals include successful I/O resource mapping, correct GPIO counts per `pdev->id`, GPIO direction/get/set on both core and resume banks, optional warning when GPE setup fails, edge IRQ delivery through ACPI GPE, and GPE handler removal on device teardown.
