# Research: sources/linux/drivers/clk/meson/s4-pll.c

## Purpose
This file describes the Amlogic S4 PLL controller and exports the PLL-side clock tree: fixed PLL outputs, GP0, HIFI, HDMI PLLs, and the MPLL fractional outputs. It is the analog-side companion to `s4-peripherals.c`, providing the high-frequency roots that peripheral and media clocks select as parents.

## Important APIs/Data Structures
The implementation is built from `struct clk_regmap` instances carrying `meson_clk_pll_data`, `meson_clk_mpll_data`, `clk_regmap_div_data`, and `clk_regmap_gate_data`. `pll_mult_range` and `reg_sequence` tables constrain and initialize programmable PLLs. `s4_pll_hw_clks[]` maps DT clock IDs from `amlogic,s4-pll-clkc.h` to actual `clk_hw` objects, and `s4_pll_clkc_data` advertises both the clocks and the initial register writes to `meson_clkc_mmio_probe`.

## Control Flow
Runtime behavior is mostly delegated to common Meson PLL ops. The file encodes the control flow implicitly by layering DCO clocks, post-dividers, and gates: for example GP0 and HIFI expose a programmable DCO followed by a divider, while each MPLL path uses a fixed predivider, a fractional MPLL divider block, and a gate. Probe enters through `meson_clkc_mmio_probe`, which applies `s4_pll_init_regs`, maps registers, registers all declared clocks, and exposes them for OF consumers.

## Dependencies
It depends on `clk-pll.h`, `clk-mpll.h`, `clk-regmap.h`, and `meson-clkc-utils.h`, plus the common clock framework and OF/platform support. The driver reuses shared Meson ops such as `meson_clk_pll_ops`, `meson_clk_pll_ro_ops`, `meson_clk_mpll_ops`, `clk_regmap_divider_ops`, and `clk_regmap_gate_ops`.

## Integration Points
Consumers are any clock trees or devices that reference IDs from `amlogic,s4-pll-clkc.h` or parent names like `gp0_pll`, `hifi_pll`, `mpll0`, and `hdmi_pll`. `s4-peripherals.c` is the main immediate consumer, especially for display and media branches. The compatible string `amlogic,s4-pll-clkc` binds the whole provider through a single platform driver.

## Risks
The fixed PLL section is explicitly read-only because ROM configured it and kernel writes can crash the system; that makes this file sensitive to accidental op changes or incorrect assumptions about writability. PLL init sequences are opaque magic values, so a small drift from vendor programming can cause lock failures or unstable analog behavior. Rate propagation is also high impact because these roots feed many downstream clocks.

## Test/Build Signals
Build success requires the Meson PLL helper code and the S4 DT binding header. At runtime, successful probe of `s4-pll-clkc`, stable lock behavior, and sensible summaries for `fixed_pll`, `gp0_pll`, `hifi_pll`, `hdmi_pll`, and `mpll*` are the main signals. Display, audio, and high-speed peripheral bring-up indirectly validate that the parent PLL frequencies and enable bits are described correctly.
