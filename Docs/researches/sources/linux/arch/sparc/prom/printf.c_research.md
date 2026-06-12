# Research: sources/linux/arch/sparc/prom/printf.c

## Purpose
Implements the internal PROM-backed formatted output path used for very early or firmware-routed diagnostics.

## Important APIs/Data Structures
- Entry points: `prom_write()` and `prom_printf()`.
- Important buffers and locking: `ppbuf`, `console_write_buf`, and `console_write_lock`.

## Control Flow
- `prom_printf()` formats into `ppbuf` with `vscnprintf()` and hands the result to `prom_write()`.
- `prom_write()` converts `\n` to PROM-friendly `\r\n`, batches writes into `console_write_buf`, and serializes access with a raw spinlock before calling `prom_console_write_buf()`.

## Dependencies
- Depends on the lower-level console writer provided by the PROM console files and on generic formatting helpers from the kernel core.

## Integration Points
- Used by other PROM and early arch files when output must go through firmware instead of the regular console stack.

## Risks
- Because this runs early and under raw locking, recursive use or buffer-handling mistakes can be hard to recover from.
- The file explicitly notes that widespread `prom_printf()` use is discouraged in favor of `printk()` except for very early scenarios.

## Test/Build Signals
- Runtime signal is readable PROM output with correct newline handling during early boot or firmware-managed debug sessions.
