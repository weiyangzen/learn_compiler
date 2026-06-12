# Research: sources/linux/arch/mips/kernel/early_printk.c

## Purpose
Registers a minimal boot console that prints through `prom_putchar()` so early boot messages can appear before the normal console subsystem is initialized.

## Important APIs/Data Structures
Important items are `early_console_write`, the `early_console_prom` descriptor, and `setup_early_printk()`.

## Control Flow
When early printk is requested and no early console is already installed, `setup_early_printk()` points the global `early_console` at `early_console_prom` and registers it. The write callback emits `\r` before `\n` and forwards bytes to `prom_putchar()`.

## Dependencies
Depends on the generic console/printk framework, `asm/setup.h` for the `early_console` and `prom_putchar` hooks, and a platform-specific `prom_putchar` implementation.

## Integration Points
Integrated into early boot paths and often paired with UART-backed `prom_putchar` implementations such as the 8250 helper in `early_printk_8250.c`.

## Risks
Early consoles run before locking and full driver infrastructure exist. A bad `prom_putchar` backend can stall boot output or fault in a stage where recovery options are limited.

## Test/Build Signals
Build signal is inclusion under `CONFIG_EARLY_PRINTK`. Runtime evidence is visible early printk output before the standard console driver probes.
