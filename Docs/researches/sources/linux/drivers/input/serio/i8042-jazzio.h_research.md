# Research: sources/linux/drivers/input/serio/i8042-jazzio.h

## Purpose
`i8042-jazzio.h` adapts `i8042.c` to MIPS Jazz systems. It maps keyboard and mouse access to the Jazz keyboard hardware structure instead of PC I/O ports.

## Important APIs/data structures
The header defines `R4030/serio*` physical names, `JAZZ_KEYBOARD_IRQ`, `JAZZ_MOUSE_IRQ`, register macros into `jazz_kh`, and inline data/status/command accessors. Platform init and exit are present but mostly no-ops, with disabled memory-region reservation.

## Control flow
When `CONFIG_MACH_JAZZ` selects this backend, the common driver calls `i8042_platform_init()`, then probes using the provided accessors and IRQ numbers. The common driver handles controller init, AUX/KBD setup, and serio registration.

## Dependencies
It depends on `<asm/jazz.h>` for `jazz_kh` and IRQ constants. The header is compiled as part of `i8042.c`.

## Integration points
This file is only the hardware abstraction layer. It integrates with `i8042.c` through the exact macro/function contract declared in `i8042.h`, producing standard serio ports for upper keyboard/mouse drivers.

## Risks
Resource reservation is disabled because the address is virtual, so external platform setup must prevent conflicting users. Hardware assumptions are minimal; all protocol probing happens in the common driver.

## Test/build signals
Build with Jazz machine support. Runtime success is common i8042 probe output using `R4030/serio0` and `R4030/serio1`, with interrupts arriving on the Jazz keyboard and mouse IRQs.
