# Research: sources/linux/drivers/tty/serial/earlycon-riscv-sbi.c

## Purpose
This file provides a RISC-V SBI-backed early console implementation. It allows early printk output through either the SBI debug console extension or the legacy SBI v0.1 console putchar path.

## Important APIs and Data Structures
The file defines `sbi_putc()`, `sbi_0_1_console_write()`, `sbi_dbcn_console_write()`, and `early_sbi_setup()`. It uses `struct earlycon_device` through `console->data`, serial-core `uart_console_write()` for legacy byte output, and SBI helper APIs `sbi_console_putchar()` and `sbi_debug_console_write()`.

## Control Flow
Early console registration calls `early_sbi_setup()`. If `sbi_debug_console_available` is true, the console write callback is set to `sbi_dbcn_console_write()`, which repeatedly asks the SBI debug console to write the remaining buffer and stops on error. Otherwise, when `CONFIG_RISCV_SBI_V01` is enabled, the callback uses `uart_console_write()` with `sbi_putc()` to emit one character at a time. If neither path is available, setup returns `-ENODEV`.

## Dependencies
The implementation depends on RISC-V SBI support from `<asm/sbi.h>`, earlycon registration infrastructure, serial core console formatting, and build-time availability of `CONFIG_RISCV_SBI_V01` for the legacy path.

## Integration Points
`EARLYCON_DECLARE(sbi, early_sbi_setup)` registers the `earlycon=sbi` name. The file does not use MMIO or platform resources; it integrates entirely through SBI firmware calls and the generic earlycon console object.

## Risks
Availability depends on firmware support. The debug-console write path must handle partial writes and negative errors; it exits on error without retry policy. The legacy v0.1 path is gated by build configuration and uses character-by-character output, which can be slow.

## Test and Build Signals
Build signals include RISC-V architecture SBI headers and earlycon support. Runtime signals include successful `earlycon=sbi` setup, selection of DBCN when advertised by firmware, fallback to SBI v0.1 when configured, and visible boot console output before the normal console driver is available.
