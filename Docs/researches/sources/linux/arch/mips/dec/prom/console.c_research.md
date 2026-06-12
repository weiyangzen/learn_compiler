# Research: sources/linux/arch/mips/dec/prom/console.c

## Purpose
- Supplies an early boot console that writes through DEC PROM `printf` support before full console drivers are available.

## Important APIs and Data Structures
- `prom_console_write()` chunks strings into an 80-byte local buffer and calls `prom_printf("%s", buf)`.
- `promcons` is a `struct console` marked `CON_BOOT | CON_PRINTBUFFER`.
- `register_prom_console()` registers the console.

## Control Flow
- Registration happens explicitly from `prom/init.c`.
- Each write splits large buffers into null-terminated chunks to satisfy PROM formatting expectations.

## Dependencies
- Depends on PROM callback initialization having already set up `prom_printf`.

## Integration Points
- Provides the earliest formatted output path during DEC PROM boot.

## Risks
- PROM console output is synchronous and minimal; if callback vectors are wrong, early boot diagnostics disappear.

## Test/Build Signals
- Signal is visible boot logging before normal serial/framebuffer consoles come online.
