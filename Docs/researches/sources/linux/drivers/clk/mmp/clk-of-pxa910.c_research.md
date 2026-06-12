# Research: sources/linux/drivers/clk/mmp/clk-of-pxa910.c

## Purpose
- Performs DT-based early clock and reset registration for the PXA910 SoC, covering MPMU, APMU, APBC, and APBCP register blocks.

## Important APIs/Data Structures
- `struct pxa910_clk_unit` stores the four MMIO bases and shared onecell provider state.
- Static descriptor arrays define fixed roots/factors, a UART factor clock, APBC/APBCP mux and gate clocks, APMU mux/divider/gate clocks, and reset mappings.
- Initialization is split across `pxa910_pll_init()`, `pxa910_apb_periph_clk_init()`, `pxa910_axi_periph_clk_init()`, and `pxa910_clk_reset_init()`.

## Control Flow
- `pxa910_clk_init()` maps all four banks, creates the provider, registers root clocks, then registers APB/APBCP clocks, AXI clocks, and resets.
- APBC and APBCP UART clocks are modeled as mux-plus-gate pairs, while APMU clocks are modeled as mux/divider/gate trees.
- Reset registration concatenates APBC and APBCP reset cells into one reset controller namespace.

## Dependencies
- Uses `dt-bindings/clock/marvell,pxa910.h` plus local MMP clock/reset helpers.

## Integration Points
- Registered through `CLK_OF_DECLARE(pxa910_clk, "marvell,pxa910-clock", ...)`.
- Exposes a single reset provider keyed by clock IDs from both APBC and APBCP domains.

## Risks
- In `pxa910_clk_reset_init()`, APBCP reset cells are populated with `apbc_base + offset` instead of `apbcp_base + offset`, which looks like a real reset-register mapping risk.
- The initializer does not unmap all previously mapped regions on every error path.

## Test/Build Signals
- Build signal: early boot clock provider rather than a platform driver.
- Runtime signal: MMIO mapping failures are logged explicitly, and shared registration helpers report per-clock failures.
