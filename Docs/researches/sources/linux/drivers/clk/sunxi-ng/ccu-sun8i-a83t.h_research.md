# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun8i-a83t.h

## Purpose
This header defines the exported clock index layout for the A83T CCU driver. It captures the dual-CPU-cluster structure, exported bus clocks, selected module clocks, and the final clock count used to size the provider's onecell array.

## Important APIs/Data Structures
- Clock ID macros such as `CLK_PLL_C0CPUX`, `CLK_PLL_C1CPUX`, `CLK_AXI0`, `CLK_AXI1`, `CLK_CCI400`, `CLK_DRAM`, and `CLK_MBUS`.
- `CLK_NUMBER` defines the onecell table size as `CLK_GPU_HYD + 1`.
- Included DT binding headers import the public clock and reset ABI for A83T consumers.

## Control Flow
- No runtime logic exists in this header.
- The indices drive compile-time population of `sun8i_a83t_hw_clks` in the corresponding C file.

## Dependencies
- `dt-bindings/clock/sun8i-a83t-ccu.h`
- `dt-bindings/reset/sun8i-a83t-ccu.h`
- `ccu-sun8i-a83t.c`, which uses these macros to map exported `clk_hw` objects.

## Integration Points
- Defines the ABI used by DT consumers requesting A83T clocks from the main CCU provider.
- The comments clarify which PLLs or CPU clocks are exported elsewhere or omitted locally, helping explain the gaps in numbering.

## Risks
- The A83T clock tree is more heterogeneous than the simpler A23/A33 case; a header/index mismatch would be harder to spot because many clocks are cluster- or display-specific.
- `CLK_NUMBER` depends on the last exported ID remaining `CLK_GPU_HYD`.

## Test/Build Signals
- Build success depends on these indices matching the `sun8i_a83t_hw_clks` assignments in the implementation file.
- Runtime validation is indirect through correct client resolution of binding-defined indices.

