# Research: sources/linux/drivers/clk/ti/clock.h

## Purpose
This header is the internal contract for the TI clock driver subtree. It defines the private clock object layouts, shared flags, `clkctrl` descriptor formats, alias helpers, exported ops, and the function prototypes that tie the TI clock implementation files together.

## Important APIs/data structures
- `struct clk_omap_divider` and `struct clk_omap_mux`: private runtime objects used by `divider.c` and `mux.c`.
- TI clock taxonomy enums: `TI_CLK_*` and component types `CLK_COMPONENT_TYPE_*`.
- Shared flag sets:
  - generic flags like `CLKF_INDEX_POWER_OF_TWO` and `CLKF_SET_RATE_PARENT`
  - gate flags like `CLKF_WAIT`, `CLKF_HSDIV`, `CLKF_CLKDM`
  - DPLL flags like `CLKF_LOW_POWER_STOP`, `CLKF_J_TYPE`
  - clkctrl flags like `CLKF_SW_SUP`, `CLKF_HW_SUP`, `CLKF_NO_IDLEST`, and SoC masks
- `struct ti_dt_clk`: alias mapping object used by `ti_dt_clocks_register()`.
- `struct omap_clkctrl_div_data`, `struct omap_clkctrl_bit_data`, `struct omap_clkctrl_reg_data`, `struct omap_clkctrl_data`: declarative formats consumed by `clkctrl.c` and SoC description files.
- Function prototypes for all cross-file entry points, including registration helpers, clockdomain helpers, DPLL helpers, and exported `clk_ops`.

## Control flow
This file does not execute logic itself; its control role is architectural. It standardizes the shapes of objects allocated in one file and consumed in another. For example, `clkctrl.c` allocates `struct clk_omap_mux` and `struct clk_omap_divider` according to these definitions, while the operational code in `mux.c` and `divider.c` later interprets them.

## Dependencies
- Public TI clock types from `linux/clk/ti.h`.
- Common clock framework types such as `struct clk_hw`, `struct clk_ops`, and divider tables.
- Every TI driver in this subset includes this header directly or indirectly.

## Integration points
- SoC data files export `omap_clkctrl_data` arrays declared here.
- Runtime driver files share function prototypes and ops table declarations through this header.
- Alias macros like `DT_CLK()` are used by SoC init files to build `ti_dt_clk` arrays.

## Risks
- Flag values are reused across domains (`CLKF_*` for gate, DPLL, and clkctrl contexts), so misapplied flags can produce confusing behavior.
- This is a high-coupling header: structural changes ripple across most TI clock files.
- The header assumes external definitions from `linux/clk/ti.h`; changes there can silently invalidate local assumptions.

## Test/build signals
- Build signal: this header must stay consistent with every TI source in the subtree; compile failures usually indicate drift in shared structs or prototypes.
- Runtime signal: many bugs from this layer appear as cross-file mismatches rather than local failures.
