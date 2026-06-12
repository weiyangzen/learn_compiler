# Research: sources/linux/arch/x86/boot/early_serial_console.c

## Purpose
Parses boot command-line hints for an early serial console and initializes a simple 8250-compatible UART so setup or decompressor code can print diagnostics before the full console stack exists.

## Important APIs/Data Structures
- `early_serial_init` programs line control, modem control, and divisor registers for a chosen port and baud rate.
- `parse_earlyprintk` handles legacy `earlyprintk=` formats such as `serial,0x3f8,115200` or `ttyS0,115200`.
- `probe_baud` reads divisor latch values back out of a UART to infer the active speed.
- `parse_console_uart8250` understands `console=uart8250,io,...` and related aliases.
- `console_init` is the public entry point that tries `earlyprintk` first and `console=` second.

## Control Flow
Setup or decompressor code calls `console_init`, which first looks for `earlyprintk=` options and programs the chosen UART if found. If no explicit early port was configured, it looks for a `console=uart8250,io,...` form and either parses the baud or probes it from hardware. Once `early_serial_base` is set, higher-level `putchar`/`__putstr` helpers can mirror output to serial.

## Dependencies
Depends on the boot command-line parser, string conversion helpers, and port-I/O macros from `boot.h`/`io.h`. In TDX guests those I/O operations may already have been replaced with hypercalls.

## Integration Points
This file is shared between the regular setup code and the compressed kernel, giving both early stages a uniform serial logging path. `main.c` and `misc.c` both call `console_init()`.

## Risks
It trusts firmware-reported or user-supplied port numbers and mostly assumes 8250-compatible behavior. If the command-line parser finds multiple consoles, only the final parse path used here matters, which can surprise users expecting full console precedence logic.

## Test/Build Signals
Build signal is successful inclusion when `CONFIG_EARLY_PRINTK` is enabled. Runtime signal is visible early serial output from setup or decompression before the main kernel console comes up.
