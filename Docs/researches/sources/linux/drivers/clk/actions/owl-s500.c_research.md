# Research: sources/linux/drivers/clk/actions/owl-s500.c

## Purpose
Defines the complete clock and reset topology for the Actions Semi S500 CMU and registers it as a platform clock provider.

## Important APIs/Data Structures
- Static PLL declarations such as `ethernet_pll_clk`, `core_pll_clk`, `ddr_pll_clk`, `audio_pll_clk`.
- Parent arrays for muxes like `dev_clk_mux_p`, `sd_clk_mux_p`, `uart_clk_mux_p`.
- Rate tables: `clk_audio_pll_table`, `sd_factor_table`, `de_factor_table`, `nand_div_table`, and others.
- Topology tables: `s500_clks[]`, `s500_hw_clks`, `s500_resets[]`, `s500_clk_desc`.
- Probe path: `s500_clk_probe()` and `s500_clk_driver`.

## Control Flow
The file first declares all root PLLs, simple gates/dividers/factors, and composite clocks that model S500’s CMU register fields. It then builds `s500_clks[]` so `owl_clk_regmap_init()` can inject the regmap into every clock object, and `s500_hw_clks` so `owl_clk_probe()` can register the public onecell provider. `s500_clk_probe()` initializes the regmap, allocates/registers a reset controller using `s500_resets`, and then delegates final clock registration to `owl_clk_probe()`. Registration is wired into boot through `core_initcall()` on a platform driver matching `"actions,s500-cmu"`.

## Dependencies
- All Owl helper layers: common, gate, mux, divider, factor, composite, PLL, and reset.
- Device tree clock/reset bindings for S500 clock IDs and reset IDs.
- Platform bus, regmap MMIO, and reset-controller frameworks.

## Integration Points
- Exports an OF clock provider and reset controller from the CMU node.
- Supplies named clocks for subsystems such as SD, UART, HDMI audio, NAND, DE/VDE/VCE, NIC, and Ethernet.
- Depends on the generic helpers to implement rate changes and gate semantics.

## Risks
- `s500_clk_probe()` ignores the return value from `owl_clk_regmap_init()`, so subsequent reset registration or clock operations may dereference an uninitialized regmap on failure.
- The file hardcodes a large static topology; any mismatch with hardware binding IDs in `s500_hw_clks` can silently connect consumers to the wrong clock.
- Reset registration logs failures but still continues to register clocks.

## Test/Build Signals
- Build signal is successful compile of the large static topology and link against `clk-owl.o`.
- Runtime signals include platform-driver probe, OF provider registration, and usable clock/reset IDs for S500 consumers.
