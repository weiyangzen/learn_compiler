# Research: sources/linux/drivers/tty/serial/earlycon-semihost.c

## Purpose
This file provides an early console that writes through architecture semihosting. It is intended for early boot environments where a debugger or simulator implements semihosting output.

## Important APIs and Data Structures
The file defines `smh_write()` and `early_smh_setup()`. It uses `struct earlycon_device` through `console->data`, serial-core `uart_console_write()`, and the architecture-provided `smh_putc()` callback from `<asm/semihost.h>`.

## Control Flow
When the earlycon core matches the `smh` name, `early_smh_setup()` assigns `smh_write()` as the console write callback. `smh_write()` calls `uart_console_write()` so newline handling and per-character emission are delegated to serial-core console helpers and `smh_putc()`.

## Dependencies
The implementation depends on semihosting support in the target architecture, generic early console registration, and serial-core console formatting helpers.

## Integration Points
`EARLYCON_DECLARE(smh, early_smh_setup)` registers `earlycon=smh`. There is no MMIO mapping, IRQ, clock, devicetree, or platform-device interaction in this file; the console is backed entirely by semihosting calls.

## Risks
Semihosting output only works when the runtime environment supports it; on real hardware without a debugger/simulator, it may trap or be unusable depending on architecture behavior. The file provides write-only output and no setup validation beyond assigning the callback.

## Test and Build Signals
Build signals include availability of `<asm/semihost.h>` and earlycon support. Runtime signals include successful `earlycon=smh` registration and visible early boot output in a semihosting-capable debugger or emulator.
