# Research: sources/linux/drivers/clk/socfpga/clk-pll-a10.c

## Purpose
This file implements Arria10-era PLL registration and rate recalculation for SoCFPGA clock-manager DT nodes.

## Important APIs/Data Structures
- `clk_pll_recalc_rate()` reconstructs the PLL output from VCO1 register fields `DIVF` and `DIVQ`.
- `clk_pll_get_parent()` exposes the two-bit parent selector encoded in the PLL control register.
- `clk_pll_ops` bundles those callbacks for CCF.
- `clk_mgr_a10_base_addr` is the shared mapped base used by the Arria10 gate and peripheral drivers.

## Control Flow
`__socfpga_pll_init()` allocates a `struct socfpga_pll`, finds the shared `"altr,clk-mgr"` node, maps its register base, computes the PLL register address from the DT `reg` property, fills parent names from DT, registers the `clk_hw`, and publishes it as a simple provider. `socfpga_a10_pll_init()` is just a thin wrapper supplying `clk_pll_ops`.

The file runs very early through the `CLK_OF_DECLARE()` registration in `clk.c`, which is why it also initializes the global base address later reused by the Arria10 gate and peripheral drivers.

## Dependencies
- Linux CCF, DT, MMIO, and slab allocation helpers.
- Shared SoCFPGA types from local `clk.h`.

## Integration Points
- Establishes `clk_mgr_a10_base_addr` for sibling Arria10 drivers.
- Publishes PLL clocks that become parents for the rest of the Arria10 clock tree.

## Risks
- Mapping the global clock-manager base per clock-node initialization is simple but assumes a coherent single-instance environment.
- A bad `reg` property or wrong parent order in DT yields a registered but incorrect PLL.
- The file does not validate power/reset state; it only reports rate from current hardware contents.

## Test/Build Signals
- Registration/provider failures emit explicit errors.
- Correct derived PLL rates are the main runtime signal, especially because later Arria10 clocks depend on them.
