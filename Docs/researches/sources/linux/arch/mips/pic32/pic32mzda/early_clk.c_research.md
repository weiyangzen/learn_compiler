# Research: sources/linux/arch/mips/pic32/pic32mzda/early_clk.c

## Purpose
This file computes early system and peripheral clock rates for PIC32MZDA before the full clock framework is necessarily available. It reads oscillator and PLL registers directly to derive the CPU and peripheral-bus frequencies used by early code.

## Important APIs/data structures
- `pic32_get_sysclk()`: derives the active system clock from oscillator and SPLL configuration.
- `pic32_get_pbclk(int bus)`: derives a peripheral bus clock by dividing the system clock by the selected PB divisor.
- Local register constants for `OSCCON`, `SPLLCON`, and `PB1DIV`.

## Control flow
`pic32_get_sysclk()` remaps the oscillator block, reads the current oscillator and SPLL settings, decodes PLL input/divider/multiplier/output divider and FRC division state, branches on the current oscillator source, computes the effective frequency, unmaps the region, and returns the result. `pic32_get_pbclk()` remaps the same block, reads the selected PBx divider register based on the requested bus number, unmaps, calls `pic32_get_sysclk()`, and divides accordingly.

## Dependencies
- PIC32 base oscillator address from platform data.
- Direct MMIO access via `ioremap()` and raw reads.
- `pic32mzda.h` for exported declarations.

## Integration points
- Used by `early_console.c` to program UART baud rate.
- Used by `time.c` to set `mips_hpt_frequency`.

## Risks
- Repeated `ioremap()`/`iounmap()` on every query is simple but inefficient.
- Clock derivation depends on hand-coded PLL math and oscillator enum meanings; any hardware variation would break the computed rates.
- There is no validation of the `bus` argument beyond arithmetic against `PB1DIV`.

## Test/build signals
- Indirectly validated by correct UART baud rate and timer frequency.
- `time.c` logs the computed CPU clock in MHz, which helps confirm these calculations.
