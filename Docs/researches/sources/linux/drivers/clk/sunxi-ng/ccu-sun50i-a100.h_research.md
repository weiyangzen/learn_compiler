# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a100.h

## Purpose
This header defines the local exported-clock index space for the A100 main CCU driver. It augments the public dt-bindings with local helper-root numbering and the final upper bound used for the onecell clock provider.

## Important APIs/data structures
- It includes the public `sun50i-a100-ccu` clock and reset dt-bindings.
- Local exported roots include `CLK_OSC12M`, `CLK_PLL_CPUX`, `CLK_PLL_DDR0`, `CLK_PLL_PERIPH0_2X`, `CLK_PLL_COM_AUDIO`, `CLK_AXI`, `CLK_CPUX_APB`, and `CLK_AHB3`.
- Comments mark intentional exported boundaries, such as `PLL_PERIPH0` being exported for PRCM and `CPUX`/`APB1` being exported for DVFS/PIO interactions.
- `CLK_NUMBER` is defined as `CLK_CSI_ISP + 1`.

## Control flow
The header has no executable flow. It establishes the index contract that `ccu-sun50i-a100.c` uses when populating `sun50i_a100_hw_clks`.

## Dependencies
Its dependencies are the A100 clock/reset dt-binding headers. The file assumes the public IDs remain compatible with the local exported helper slots defined here.

## Integration points
Direct integration is with `ccu-sun50i-a100.c`; indirect integration is with every device-tree consumer of the A100 CCU, especially clients that rely on exported helper clocks rather than only peripheral gates.

## Risks
This header carries more policy comments than some peers, which is useful, but it also means maintenance has to keep the comments, local numbering, and exported table in sync. Any mismatch can break PRCM, DVFS, or PIO-adjacent consumers in non-obvious ways.

## Test/build signals
There are no direct tests. The primary signals are successful compilation of the indexed onecell table in the driver and correct runtime resolution of A100 clock IDs from device tree.
