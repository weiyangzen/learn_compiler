# Research: sources/linux/arch/mips/alchemy/common/clock.c

## Purpose
This file exposes Alchemy SoC clocks to the Linux common clock framework. It models the root oscillator, CPU clock, AUX PLLs, fixed-factor bus and memory clocks, frequency generators, and internal consumer mux/divider clocks for different Au1xxx variants.

## Important APIs/Data Structures
Important structures are `alchemy_auxpll_clk`, `alchemy_fgcs_clk`, and the CPU-specific internal-clock name tables and alias table.
The main APIs are the various `clk_ops` implementations for CPU, AUX PLL, frequency-generator v1/v2, and internal-source mux clocks.
Key entry points are `alchemy_set_lpj()` and the `postcore_initcall` `alchemy_clk_init()`.

## Control Flow
`alchemy_clk_init()` builds the clock tree in layers: fixed 12 MHz root clock, CPU clock, AUX PLLs, fixed-factor sysbus and peripheral clocks, memory and L/R clocks, then six programmable frequency generators and up to six internal consumer mux clocks. The exact parent sets and divider behavior are chosen by `alchemy_get_cputype()`, with Au1300 getting a richer model than older parts. Registration also installs clock aliases that generic drivers may request by legacy names.

## Dependencies
The file depends on `COMMON_CLK`, clock-provider APIs, Alchemy register accessors, and correct SoC type detection. It also relies on bootloader-programmed initial register state for read-only clocks like sysbus and memory clock.

## Integration Points
Drivers obtain clocks registered here by name or alias. UART setup in `platform.c` fetches `ALCHEMY_PERIPH_CLK`, and many board or peripheral drivers indirectly depend on these names being stable.

## Risks
The code assumes a 12 MHz root crystal unless told otherwise, which is correct for documented boards but still a hard-coded policy. Some early Au1000 parts have write-only PLL state, so the CPU clock rate falls back to a fixed assumption. The register programming model is variant-specific and stateful, especially around parent selection and enable state on Au1300.

## Test/Build Signals
`MIPS_ALCHEMY` selects `COMMON_CLK`, so this file should compile whenever Alchemy is enabled. Runtime confirmation is the `Alchemy clocktree installed` log and successful clock lookup by platform drivers such as the UART registration path.
