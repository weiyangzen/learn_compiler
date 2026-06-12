# Research: sources/linux/drivers/clk/socfpga/clk-agilex.c

## Purpose
This file is the top-level clock-manager driver for Intel Agilex and N5X-class SoCFPGA platforms. It describes the major PLLs, free-running intermediate clocks, gated outputs, and probe-time registration order for those families.

## Important APIs/Data Structures
- Large static parent-data arrays such as `pll_mux`, `mpu_free_mux`, `emac_mux`, and `gpio_db_mux` define DT-facing parent relationships by firmware clock name.
- Descriptor tables `agilex_pll_clks`, `n5x_main_perip_c_clks`, `agilex_main_perip_c_clks`, `agilex_main_perip_cnt_clks`, and `agilex_gate_clks` encode the whole topology.
- Helper registration wrappers `agilex_clk_register_pll()`, `n5x_clk_register_pll()`, `agilex_clk_register_c_perip()`, `n5x_clk_register_c_perip()`, `agilex_clk_register_cnt_perip()`, and `agilex_clk_register_gate()` adapt the descriptor arrays to shared S10/N5X constructor functions.
- `agilex_clkmgr_init()` and `n5x_clkmgr_init()` are the real per-family probe bodies.

## Control Flow
Platform probe resolves a function pointer from DT match data and calls either `agilex_clkmgr_init()` or `n5x_clkmgr_init()`. Each path maps the clock-manager register region, allocates a `struct stratix10_clock_data` with a onecell table prefilled with `ERR_PTR(-ENOENT)`, then registers clocks in dependency order: PLLs first, then PLL counter outputs, then intermediate counted/bypass-aware clocks, then final gates.

After registration, the driver publishes a onecell provider with `of_clk_add_hw_provider()`. The only family-specific difference in the init order is whether PLL counter outputs use the standard Agilex constructor path or the N5X-specific constructor path.

## Dependencies
- Linux platform-driver, DT, MMIO resource-mapping, and CCF infrastructure.
- Shared SoCFPGA descriptor/constructor definitions from `stratix10-clk.h`.
- Clock IDs from `dt-bindings/clock/agilex-clock.h`.

## Integration Points
- Consumes helper constructors from `clk-pll-s10.c`, `clk-periph-s10.c`, and `clk-gate-s10.c`.
- Publishes the final clock provider for Agilex/N5X DT consumers.
- Uses DT match-data dispatch instead of multiple separate platform drivers for the two close families.

## Risks
- The topology is heavily data-driven; incorrect descriptor ordering or IDs can leave holes in the provider table without aborting probe.
- Registration wrappers log failures and continue, so partial trees are possible.
- Parent data is expressed by string/fw-name pairs, making the driver sensitive to DT naming drift.

## Test/Build Signals
- Successful probe requires MMIO mapping, allocation, helper registration, and provider publication.
- Registration failures print per-clock error messages naming the failing descriptor.
- There are no explicit tests; validation depends on downstream devices resolving the expected Agilex/N5X clock IDs.
