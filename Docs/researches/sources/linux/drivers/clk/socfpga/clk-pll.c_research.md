# Research: sources/linux/drivers/clk/socfpga/clk-pll.c

## Purpose
This file implements the legacy 32-bit SoCFPGA PLL driver used with early clock-manager DT nodes. It reads PLL rates, reports parent selection, and publishes simple per-node clock providers during early boot.

## Important APIs/Data Structures
- `clk_pll_recalc_rate()` derives output frequency from `DIVF` and `DIVQ` fields unless the global bypass register says the main PLL is bypassed.
- `clk_pll_get_parent()` reports the selected reference parent from the PLL register.
- `clk_pll_ops` is the CCF operations table for these legacy PLLs.
- `clk_mgr_base_addr` is the shared global register base later used by legacy gate and peripheral drivers.

## Control Flow
`__socfpga_pll_init()` reads the node-local `reg` offset, allocates a `struct socfpga_pll`, locates and maps the shared `"altr,clk-mgr"` node, builds the live PLL register address, fills parent names from DT, registers the clock, and publishes it with `of_clk_add_hw_provider()`. `socfpga_pll_init()` simply invokes that helper with `clk_pll_ops`.

The driver is intended for early DT boot and is wired through `CLK_OF_DECLARE()` in `clk.c`, which means these PLLs can exist before regular platform-driver probing begins.

## Dependencies
- Linux CCF, DT, MMIO, and slab helpers.
- Shared legacy SoCFPGA definitions from local `clk.h`.

## Integration Points
- Establishes `clk_mgr_base_addr` for sibling legacy files `clk-gate.c` and `clk-periph.c`.
- Publishes PLL clocks used as parents elsewhere in the legacy SoCFPGA tree.

## Risks
- The bypass test is hard-coded to `MAINPLL_BYPASS`, so behavior is specific to the legacy layout assumed by this driver.
- Global base mapping and per-node initialization are tightly coupled; multi-instance assumptions would be risky.
- Rate reporting depends entirely on current hardware state and does not validate power/reset conditions.

## Test/Build Signals
- Explicit error logs exist for clock registration and provider publication failures.
- Correct PLL parent/rate observation by downstream consumers is the main runtime signal.
