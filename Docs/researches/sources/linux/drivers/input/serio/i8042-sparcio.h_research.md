# Research: sources/linux/drivers/input/serio/i8042-sparcio.h

## Purpose
`i8042-sparcio.h` provides the SPARC backend for `i8042.c`. It discovers PS/2 keyboard/mouse resources from Open Firmware platform devices or uses hardcoded JavaStation values.

## Important APIs/data structures
The header defines dynamic IRQ variables, `kbd_iobase`, SPARC physical names, inline MMIO accessors, OF match table for `"8042"`, and a small platform driver used only to collect child keyboard/mouse resources.

## Control flow
With PCI enabled, `i8042_platform_init()` first checks for the `"SUNW,JavaStation-1"` root name and uses hardcoded IRQ/base values for that system. Otherwise it registers `sparc_i8042_driver`, whose probe walks child nodes named keyboard/mouse variants, maps keyboard registers, and records IRQs. Init fails with `-ENODEV` if either IRQ is missing; on success it forces reset-always.

## Dependencies
It depends on Open Firmware/OF platform APIs, SPARC PROM headers, MMIO mapping helpers, and `CONFIG_PCI`. Without PCI support, platform init always returns `-ENODEV`.

## Integration points
After platform init, `i8042.c` uses the header’s accessors and IRQ macros like any other backend. Platform exit unregisters the temporary OF driver for non-JavaStation systems.

## Risks
The platform driver exists to discover resources before the common i8042 platform device is registered, so init ordering is delicate. Failure paths must unmap `kbd_iobase` when discovery is incomplete. JavaStation hardcoded resources bypass OF matching.

## Test/build signals
Build with SPARC, PCI, and i8042 support. Runtime success includes successful OF resource discovery or JavaStation mapping, common i8042 registration, and `sparcps2/serio*` physical paths.
