# Research: sources/linux/include/linux/soc/pxa/smemc.h

## Purpose
Exposes PXA Static Memory Controller helpers for PCMCIA timing/socket setup, SDRAM row discovery, memory clock divider access, MDREF register access, and legacy clock-frequency queries.

## Important APIs/Data Structures
APIs include `pxa_smemc_set_pcmcia_timing()`, `pxa_smemc_set_pcmcia_socket()`, `pxa2xx_smemc_get_sdram_rows()`, `pxa3xx_smemc_get_memclkdiv()`, and `pxa_smemc_get_mdrefr()`. Legacy `pxa25x_get_clk_frequency_khz()` and `pxa27x_get_clk_frequency_khz()` are declared for family configs and otherwise return zero.

## Control Flow
Board or peripheral code programs PCMCIA timings, selects sockets, queries memory geometry/clocking, or reads MDREF through an MMIO pointer.

## Dependencies
Depends on PXA memory-controller implementation, MMIO annotations, and family config symbols.

## Integration Points
PCMCIA, memory setup, and legacy clock users coordinate with SMEMC through this header.

## Risks
Incorrect timings can break PCMCIA or flash access. Zero fallback clock values can cause invalid calculations if callers do not guard disabled configs.

## Test/Build Signals
Build signals are PXA25x/PXA27x/PXA3xx users compiling. Runtime signals include stable PCMCIA transactions, plausible SDRAM/memclk values, and no legacy fallback use on target hardware.
