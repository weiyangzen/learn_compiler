# Research: sources/linux/drivers/clk/socfpga/clk-periph-a10.c

## Purpose
This file implements Arria10-era peripheral clock registration and rate calculation. It handles simple fixed-divider or register-divider outputs plus a few free-clock parent mux cases.

## Important APIs/Data Structures
- `clk_periclk_recalc_rate()` computes rates from `fixed_div`, an optional divider register, or a low 11-bit divider field in the clock's own register.
- `clk_periclk_get_parent()` only special-cases the free clocks `mpu_free_clk`, `noc_free_clk`, and `sdmmc_free_clk`, returning parent index bits from the local clock register.
- `periclk_ops` bundles the recalc and parent callbacks.
- `socfpga_a10_periph_init()` is the DT init entry point.

## Control Flow
`__socfpga_periph_init()` allocates a `struct socfpga_periph_clk`, reads the clock's register offset, optional divider-register metadata, and optional fixed-divider property, fills parent names from DT, registers the `clk_hw`, and publishes a simple provider.

Runtime behavior is intentionally narrow: most clocks are just dividers, while only the named free clocks expose parent selection through the register's free-source field. Early DT boot reaches this file through the `CLK_OF_DECLARE` entry in `clk.c`.

## Dependencies
- Linux CCF, DT, and MMIO helpers.
- Shared SoCFPGA struct definitions and `clk_mgr_a10_base_addr`.

## Integration Points
- Consumes the Arria10 clock-manager base mapping set up by the PLL init path.
- Works alongside `clk-pll-a10.c` and `clk-gate-a10.c` to form the complete 32-bit Arria10 clock tree.

## Risks
- Parent interpretation is name-based for the free clocks, so naming drift can silently disable mux functionality.
- Divider semantics differ between `div_reg` and self-register paths; future hardware variants must match those assumptions exactly.

## Test/Build Signals
- Registration errors print the offending clock name.
- Runtime validation comes from correct rates and source selection for free clocks and their consumers.
