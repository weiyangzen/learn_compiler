# Research: sources/linux/drivers/clk/clk-s2mps11.c

## Purpose
This driver exposes low-frequency PMIC clock outputs for Samsung S2MPG10, S2MPS11, S2MPS13, S2MPS14, and S5M8767 families. It registers up to three 32.768 kHz clocks and controls their enable bits through the parent PMIC regmap.

## Important APIs/Data Structures
`struct s2mps11_clk` stores the parent PMIC pointer, child `clocks` node, `clk_hw`, registered `struct clk`, optional clkdev lookup, and the controlling register/mask. A shared static `s2mps11_clks_init[]` array provides names and `clk_ops`, while `s2mps11_clk_prepare()`, `s2mps11_clk_unprepare()`, `s2mps11_clk_is_prepared()`, and `s2mps11_clk_recalc_rate()` implement the fixed-rate gated clock behavior.

## Control Flow
`s2mps11_clk_probe()` selects the correct PMIC register based on the platform-device ID, parses the parent PMIC's `clocks` child node for optional output names, allocates a `clk_hw_onecell_data`, and registers each supported clock. For each output it sets the bit position, registers the clock, creates a clkdev lookup alias, and stores the `clk_hw` into the onecell array. After all clocks are ready it adds the OF provider on the `clocks` child node; remove drops the provider, releases the node reference, and drops each lookup.

## Dependencies
The code depends on the Samsung SEC PMIC MFD core, regmap access to the PMIC, platform child devices, and DT output naming under a `clocks` subnode. It also uses legacy `clkdev` registration in addition to OF provider registration.

## Integration Points
Integration is primarily through parent MFD instantiation and a `clocks` child node under the PMIC device tree. Consumers can use either OF clock phandles or clkdev lookup names such as `s2mps11_ap`, `s2mps11_cp`, and `s2mps11_bt`.

## Risks
The shared static `s2mps11_clks_init[]` array is mutated with DT-provided names during probe, which is acceptable for a single instance but awkward if multiple instances with different names ever coexist. Variant handling includes skipped outputs for S2MPS14, so users must not assume all three clocks exist. Error cleanup is manual and partial, making probe-path maintenance easy to regress.

## Test/Build Signals
This is a standard platform driver instantiated by the parent PMIC MFD, with both platform and OF modalias support. Runtime signals are probe logs for missing `clocks` nodes or registration failures. The file has no self-tests, so validation is successful provider creation and observable 32.768 kHz output gating on supported PMICs.
