# Research: sources/linux/include/linux/clk/at91_pmc.h

## Purpose
This header defines register offsets and bit fields for the AT91 Power Management Controller clock block.

## Important APIs/Data Structures
It is macro-heavy and exposes constants for system clock control, peripheral clock enable/disable/status, PLL registers, master clock registers, USB/audio PLL control, interrupt/status registers, fast startup, write protection, and peripheral control register fields.

## Control Flow
AT91 clock drivers use the offsets to read, write, or poll PMC registers. Typical flow is to configure oscillator or PLL bits, wait for status bits such as ready/lock indicators, select master or peripheral clock sources, and enable or disable peripheral clocks through PCER/PCDR/PCR registers.

## Dependencies
The header depends on kernel bit macros such as `BIT()` and `GENMASK()`. It does not define functions or structs; consumers provide the register base and accessors.

## Integration Points
The macros integrate low-level AT91/SAM clock and power drivers with common clock providers and platform initialization code.

## Risks
Many offsets are SoC-variant-specific. Writing an unsupported register or using a field on the wrong AT91 generation can break clock setup. Write protection requires the proper key, and status polling must use the correct ready bit for the chosen source.

## Test/Build Signals
Compilation primarily checks macro availability in AT91 clock drivers. Runtime signals are successful oscillator/PLL lock, master clock readiness, enabled peripheral clocks, and absence of write-protect violation status.
