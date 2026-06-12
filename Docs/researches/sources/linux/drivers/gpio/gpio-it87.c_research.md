# Research: sources/linux/drivers/gpio/gpio-it87.c

## Purpose
This driver exposes GPIO lines on ITE IT87xx Super I/O chips. It probes the chip through the Super I/O configuration ports, discovers the GPIO I/O base, and registers a gpiochip using port I/O access.

## Important APIs/Data Structures
`struct it87_gpio` stores the gpiochip, spinlock, I/O base/size, output-enable register base, simple-I/O base, and simple-I/O register count. Static helpers enter/exit Super I/O config mode, select logical devices, read/write registers, and set/clear bit masks. GPIO callbacks cover request, get, direction input/output, and set.

## Control Flow
Module init enters Super I/O mode, reads chip ID/revision, selects chip-specific register layout and GPIO count, fetches the GPIO base, requests the I/O region, creates line labels, and registers the gpiochip. Request enables simple I/O when supported and defaults the line to input. Exit removes the gpiochip, releases the I/O region, and frees labels.

## Dependencies
It depends on legacy x86 I/O ports `0x2e/0x2f`, `request_muxed_region`, direct `inb/outb`, module init/exit, and gpiolib.

## Integration Points
The driver is not platform-device matched; it self-probes at module init. It integrates with supported IT8613, IT8620, IT8628, IT8718, IT8728, IT8732, IT8761, IT8772, and IT8786 chip IDs.

## Risks
Global singleton state means only one chip instance is supported. Unknown chips are rejected. Super I/O access races are guarded by `request_muxed_region` and a driver spinlock, but hardware register semantics differ between variants. Some chips expose rounded-up GPIO counts for convenient calculations.

## Test/Build Signals
Build signals are module init/exit and port-I/O APIs. Runtime validation should cover detection for each supported ID, I/O region conflicts, label allocation/freeing, simple-I/O enabling, direction changes through Super I/O registers, and direct port value reads/writes.
