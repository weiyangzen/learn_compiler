# Research: sources/linux/arch/mips/pic32/pic32mzda/pic32mzda.h

## Purpose
This header declares the shared PIC32MZDA platform helper APIs used across the local source files. It groups early clock queries and configuration/control helpers behind a small common interface.

## Important APIs/data structures
- Early clock helpers: `pic32_get_pbclk(int bus)` and `pic32_get_sysclk()`.
- Configuration helpers: `pic32_config_init()`, `pic32_set_lcd_mode()`, `pic32_set_sdhci_adma_fifo_threshold()`, `pic32_get_boot_status()`, `pic32_disable_lcd()`, `pic32_enable_lcd()`.

## Control flow
There is no executable logic here. The header exists so the PIC32MZDA platform files can call into each other without duplicate prototypes.

## Dependencies
- Includes MIPS/architecture annotations through the referenced declarations.
- Consumed by the platform C files in this directory.

## Integration points
- `init.c`, `time.c`, and `early_console.c` depend on the early clock and config APIs declared here.
- External drivers can consume exported helpers such as boot status or SDHCI tuning through the declarations and corresponding exported symbols.

## Risks
- The header is small, but stale prototypes would cause subtle ABI mismatches if implementations changed.

## Test/build signals
- Build success confirms cross-file signature agreement within the PIC32MZDA platform directory.
