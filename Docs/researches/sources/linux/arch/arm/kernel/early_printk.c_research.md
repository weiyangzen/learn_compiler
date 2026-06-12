# Research: sources/linux/arch/arm/kernel/early_printk.c

## Purpose
Registers a minimal boot console that prints through the assembly-level `printascii()` routine before the normal console stack is initialized.

## Important APIs/Data Structures
Defines `early_write()`, `early_console_write()`, `setup_early_printk()`, and static `early_console_dev`. Uses global `early_console`, `register_console()`, and `early_param("earlyprintk", ...)`.

## Control Flow
When the kernel sees the `earlyprintk` parameter, `setup_early_printk()` installs `early_console_dev`. Console writes chunk the incoming buffer into temporary NUL-terminated strings and hand them to `printascii()`.

## Dependencies
Depends on the low-level assembly symbol `printascii`, generic console registration, and early boot parameter parsing.

## Integration Points
Bridges boot parameters and the early console subsystem to the low-level debug transport implemented in `debug.S`.

## Risks
The fixed 128-byte stack buffer is safe because output is chunked, but this remains a fragile early-boot path with polling transport and no advanced console semantics.

## Test/Build Signals
The primary signal is visible early console output when booted with `earlyprintk`. Successful registration also sets the global `early_console`.
