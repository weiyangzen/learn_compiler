# Research: sources/linux/drivers/input/serio/i8042-snirm.h

## Purpose
`i8042-snirm.h` is the SNI RM platform backend for `i8042.c`. It maps controller registers to memory-mapped addresses and selects IRQs based on board type.

## Important APIs/data structures
The header defines `onboard/serio*` physical names, static IRQ variables, `kbd_iobase`, register macros, inline `readb()`/`writeb()` accessors, and `i8042_platform_init()/exit()`.

## Control flow
Platform init checks `sni_brd_type`. RM200 systems ioremap `0x16000000` and use IRQs 33/44; other systems ioremap `0x14000000` and use IRQs 1/12. If mapping fails, init returns `-ENOMEM`. Exit is empty.

## Dependencies
It depends on SNI architecture definitions from `<asm/sni.h>`, memory-mapped I/O helpers, and the common i8042 driver’s globals.

## Integration points
`i8042.c` uses the selected `kbd_iobase`, IRQs, and accessors for all controller commands, data handling, and serio registration. The common driver supplies probing, reset, interrupt routing, and PM.

## Risks
The ioremap size is only four bytes while register macros access offsets `0x60` and `0x64`, reflecting platform-specific address behavior that must match hardware mapping semantics. Exit does not unmap `kbd_iobase`, so lifecycle assumptions are platform-bound.

## Test/build signals
Build with SNI RM support. Runtime success means platform init maps the base, common i8042 probing succeeds, and `onboard/serio0` plus optional `onboard/serio1` are registered with the selected IRQs.
