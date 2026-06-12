# Research: sources/linux/drivers/clk/meson/c3-pll.c

## Purpose
Implements the Amlogic C3 PLL clock controller, exported as `amlogic,c3-pll-clkc`. It describes the fixed PLL-derived fanout clocks, programmable GP0/HIFI/MCLK PLL chains, and two derived master clock outputs, then registers them through the shared Meson MMIO clock-controller probe.

## Important APIs/Data Structures
- `struct meson_clk_pll_data`: configures DCO-style PLL behavior for `c3_gp0_pll_dco`, `c3_hifi_pll_dco`, and `c3_mclk_pll_dco`.
- `struct clk_regmap_gate_data`, `struct clk_regmap_div_data`, `struct clk_regmap_mux_data`: used to build output gates, post-dividers, and MCLK selectors around the PLL cores.
- `struct pll_mult_range`: constrains valid multiplier ranges for GP0/HIFI and MCLK PLLs.
- `struct reg_sequence`: initialization sequences such as `c3_gp0_pll_init_regs`, `c3_hifi_pll_init_regs`, and `c3_mclk_pll_init_regs`.
- `c3_gp0_pll_od_table` and `c3_mpll_pll_od_table`: explicit divider tables for output-divider encodings.
- `c3_pll_hw_clks[]`: exported clock array matching the C3 PLL dt-binding clock IDs.

## Control Flow
1. The file declares read-only fixed fanout clocks from the `fix` parent, such as `fclk_50m` and `fclk_div{2,2p5,3,4,5,7}`.
2. It then defines three programmable PLL pipelines:
   - GP0 PLL DCO plus an explicit OD divider.
   - HIFI PLL DCO plus a power-of-two divider.
   - MCLK PLL DCO plus OD and final divider stages.
3. MCLK0 and MCLK1 are assembled as mux -> divider-enable gate -> divider -> final gate, allowing either PLL output, raw `mclk`, or `fclk_50m`.
4. All `clk_hw` pointers are collected into `c3_pll_hw_clks[]`.
5. The platform driver calls `meson_clkc_mmio_probe`, and runtime behavior is delegated to the generic PLL, regmap gate, regmap divider, mux, and fixed-factor ops.

## Dependencies
- Shared Meson helpers from `clk-regmap.h`, `clk-pll.h`, and `meson-clkc-utils.h`.
- The generic PLL implementation in `clk-pll.c` for lock handling, init sequences, and rate programming.
- `dt-bindings/clock/amlogic,c3-pll-clkc.h` for exported indices.
- External parents named `fix`, `top`, and `mclk`, which must be provided by surrounding firmware or sibling controllers.

## Integration Points
- Device tree compatible: `amlogic,c3-pll-clkc`.
- Supplies key parent clocks consumed by the C3 peripheral controller, notably `gp0`, `hifi`, `fclk_*`, and MCLK outputs.
- Uses the Meson common MMIO registration path rather than custom probe logic, so it slots directly into the shared clock-controller framework.

## Risks
- Divider tables intentionally cap supported values; comments note hardware supports only a smaller divider range than bit width alone suggests.
- The file documents another hardware quirk: `c3_mclk_pll` treats both register values `0` and `1` as divide-by-1 via `CLK_DIVIDER_ALLOW_ZERO`.
- PLL init sequences are literal register scripts; accidental changes can produce non-locking or unstable outputs with no type-level protection.
- Parent names are firmware-facing strings, so mismatches with DTS or sibling controllers break the graph at probe or lookup time.

## Test/Build Signals
- Build validation is mainly successful compilation against Meson clock helper headers and dt-bindings.
- Probe success depends on `meson_clkc_mmio_probe` registering every `clk_hw` in `c3_pll_hw_clks[]`.
- Runtime signals include PLL lock stability, correct derived frequencies for `fclk_*` outputs, and successful consumers of `gp0`, `hifi`, and MCLK clocks.
- Failures are likely to appear as peripheral rate mismatches or parent lookup/probe errors in the downstream C3 clock users.
