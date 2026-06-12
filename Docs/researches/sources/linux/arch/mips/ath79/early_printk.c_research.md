# Research: sources/linux/arch/mips/ath79/early_printk.c

## Purpose
This file provides ath79 early printk support across multiple UART implementations by selecting the correct putchar routine from the SoC revision ID and enabling the UART pinmux before use.

## Important APIs/Data Structures
- Output entry point: `prom_putchar()`.
- Backend routines: `prom_putchar_ar71xx()`, `prom_putchar_ar933x()`, and `prom_putchar_dummy()`.
- Initialization helpers: `prom_enable_uart()` and `prom_putchar_init()`.
- Function pointer `_prom_putchar` caches the chosen implementation.

## Control Flow
The first `prom_putchar()` call initializes `_prom_putchar` by reading the revision ID from the reset block and choosing either the AR71xx-style UART, the AR933x UART, or a dummy sink for unsupported IDs. `prom_enable_uart()` sets the GPIO function-enable bit appropriate to the detected chip. Subsequent characters are written by polling the relevant UART transmit-empty indicator, issuing the data write, and polling again for completion.

## Dependencies
- ath79 register definitions, GPIO function bits, and AR933x UART register layout.
- KSEG1 direct MMIO access.

## Integration Points
Used only for early debug output before the normal serial driver and clock framework are fully available.

## Risks
- Some newer SoCs fall back to the AR71xx UART path by convention; if pinmux or UART layout differs, early output will fail silently.
- Unsupported revision IDs deliberately select a dummy putchar instead of panicking.

## Test/Build Signals
- Enabled only with early printk support.
- Successful boot-time early console output on each supported SoC family is the runtime signal.
