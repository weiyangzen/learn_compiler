# Research: sources/linux/arch/mips/ralink/early_printk.c

## Purpose
This file implements very early serial output for Ralink/MediaTek MIPS SoCs. It writes directly to the UART before the normal serial driver and console framework are initialized.

## Important APIs/data structures
- Fixed `EARLY_UART_BASE` and `CHIPID_BASE` selection based on SoC build.
- `soc_is_mt7628()`: runtime chip check used to refine UART behavior on MT7620-family builds.
- `find_uart_base()`: scans candidate UART instances for MT7628.
- `prom_putchar(char ch)`: low-level character output hook.

## Control flow
On the first `prom_putchar()` call, the code lazily runs `find_uart_base()` and marks initialization complete. For MT7628 it scans three UART windows and picks the first one with a nonzero line-control register. Each character output then uses one of two register conventions: MT7621/MT7628 write first and poll the standard LSR `THRE` bit, while older SoCs poll a different LSR offset before and after writing the TX register.

## Dependencies
- Direct uncached MMIO through KSEG1.
- Linux serial register bit definitions.
- Build-time SoC selection macros and, for MT7628 detection, runtime chip-ID reads.

## Integration points
- Provides the architecture `prom_putchar()` hook used by early printk.
- Complements the Ralink Makefile’s `CONFIG_EARLY_PRINTK` selection.

## Risks
- UART base selection is a mix of build-time and runtime logic and assumes the first nonzero LCR belongs to the active UART on MT7628.
- No explicit pinmux or clock setup is performed here, so functionality depends on firmware/hardware defaults.
- Busy-wait loops can stall early boot if UART status bits never change.

## Test/build signals
- Early boot characters appearing on the expected serial port validate the chosen base and LSR convention.
- Missing early printk output on MT7628 can indicate the UART scan failed or chose the wrong instance.
