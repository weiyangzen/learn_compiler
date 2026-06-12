# Research: sources/linux/arch/mips/pic32/pic32mzda/early_console.c

## Purpose
This file implements early UART console support for PIC32MZDA. It parses `earlyprintk=` parameters, configures a supported UART and pin mapping directly, and provides `prom_putchar()` for pre-console debug output.

## Important APIs/data structures
- `configure_uart_pins()`: maps supported UART RX/TX pins through PPS for selected ports.
- `configure_uart()`: programs the UART mode, baud generator, and TX/RX enable bits.
- `fw_init_early_console()`: top-level early-console initialization hook.
- `prom_putchar()`: low-level character output routine used before the full console stack is active.
- Helpers `get_port_from_cmdline()` and `get_baud_from_cmdline()`.

## Control flow
`fw_init_early_console()` fetches the early command line, remaps the UART block, parses optional port and baud from `earlyprintk=ttySx,<baud>`, falls back to default port 1 and 115200 baud, and calls `setup_early_console()`. That routine first configures PPS pin routing for supported ports, stores the selected port, and programs the UART registers using `pic32_get_pbclk(2)` for baud calculation. After initialization, `prom_putchar()` busy-waits for TX FIFO availability and writes characters to the UART transmit register.

## Dependencies
- Early clock helpers from `early_clk.c`.
- Simplified PPS configuration helpers from `early_pin.c`.
- Firmware command-line accessors and PIC32 platform base addresses.

## Integration points
- Called from `plat_mem_setup()` in `init.c` when `CONFIG_EARLY_PRINTK` is enabled.
- Provides the architecture `prom_putchar()` hook used by generic early printk support.

## Risks
- Only ports 1 and 5 are supported; unsupported command-line selections silently fail to configure pins and leave the console inactive.
- Command-line parsing is intentionally simplistic and assumes a `ttyS` format.
- The UART block is permanently mapped for early output and not explicitly unmapped.

## Test/build signals
- Early boot output appearing at the expected baud rate is the main validation signal.
- Misparsed command lines or unsupported ports result in missing early printk output rather than explicit errors.
