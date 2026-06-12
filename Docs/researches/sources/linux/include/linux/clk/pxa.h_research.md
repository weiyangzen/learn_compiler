# Research: sources/linux/include/linux/clk/pxa.h

## Purpose
This header declares clock initialization and PXA3xx clock-control helpers for PXA SoCs.

## Important APIs/Data Structures
Public APIs include `pxa25x_clocks_init()`, `pxa27x_clocks_init()`, `pxa3xx_clocks_init()`, `pxa3xx_get_clk_frequency_khz()`, and `pxa3xx_clk_update_accr()`. Under non-`CONFIG_PXA3xx` builds, the PXA3xx frequency helper returns 0 and the ACCR update helper becomes a no-op macro.

## Control Flow
Board or SoC initialization passes mapped clock register bases into the generation-specific initializer. PXA3xx code may query clock frequency or update ACCR fields with disable/enable/mask values.

## Dependencies
The header depends on `void __iomem`, `u32`, and `CONFIG_PXA3xx`.

## Integration Points
It connects legacy PXA platform initialization with clock registration and low-level ACCR updates.

## Risks
The file has no include guard in the shown source, so repeated inclusion relies on normal compiler tolerance for declarations/macros. Stubbed PXA3xx APIs can hide missing platform support by returning 0/no-op.

## Test/Build Signals
Build signals include correct conditional compilation for PXA3xx. Runtime signals are successful clock initialization for PXA25x/PXA27x/PXA3xx and valid frequency reporting on PXA3xx.
