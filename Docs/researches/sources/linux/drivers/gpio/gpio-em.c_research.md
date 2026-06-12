# Research: sources/linux/drivers/gpio/gpio-em.c

## Purpose
Renesas Emma Mobile GIO driver providing GPIO and IRQ support over two MMIO regions, with IRQ domain mapping and two parent IRQ lines.

## Important APIs and Data Structures
`struct em_gio_priv` stores two base addresses, a sense lock, platform device, gpiochip, irqchip, and IRQ domain. Register macros cover GPIO enable/output/input and interrupt detection, mask, status, and type registers.

## Control Flow
Probe obtains two platform IRQs, maps two MMIO resources, reads `ngpios`, fills GPIO callbacks, creates a simple IRQ domain, requests both parent IRQs, and registers the gpiochip. GPIO direction uses `GIO_E0` and `GIO_E1`; output writes use split low/high output registers with upper-bit write masks. IRQ type programming writes four-bit fields in `GIO_IDT*`, clears pending state, and enables interrupt activation. Parent handlers loop on master status and dispatch child IRQs.

## Dependencies
Depends on OF properties, platform IRQ/MMIO resources, pinctrl request/free, IRQ domain APIs, and spinlock protection.

## Integration Points
OF compatible is `renesas,em-gio`. Driver registration uses `postcore_initcall`. GPIO `free` releases pinctrl and forces the line back to input to avoid driving it on the next request.

## Risks
The irqchip is locally mutable rather than immutable helpers. Parent IRQ handlers are requested directly, not chained. The IRQ handler loops until `GIO_MST` clears, so stuck status can be problematic. Direction-output writes value before enabling output, which is intentional but relies on register semantics.

## Test and Build Signals
Build requires irqdomain, pinctrl, and platform OF support. Runtime validation should cover two-resource mapping, both parent IRQs, all trigger types in `em_gio_sense_table`, GPIO free-to-input behavior, and child IRQ domain mapping.
