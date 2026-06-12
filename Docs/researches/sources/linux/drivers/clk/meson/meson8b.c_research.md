# Research: sources/linux/drivers/clk/meson/meson8b.c

## Purpose
This file is the legacy, non-platform Meson8/Meson8b/Meson8m2 main clock controller implementation. It statically defines the SoC clock trees, reset lines, CPU clock reparenting notifier, and OF early-init entry points for several Meson8-family compatibles.

## Important APIs/data structures
- Large numbers of `struct clk_regmap` and `struct clk_fixed_factor` objects model PLLs, MPLLs, fixed clock divisions, CPU clocks, NAND/video/peripheral composites, and SoC-specific variants.
- `struct pll_params_table` and `struct reg_sequence`: used to constrain PLL programming and apply initialization sequences such as `meson8b_hdmi_pll_init_regs` and `meson8m2_gp_pll_init_regs`.
- `struct meson8b_clk_reset_line` array `meson8b_clk_reset_bits[]`: maps reset IDs to register offsets, bit indices, and polarity.
- `struct meson8b_clk_reset`: runtime reset-controller wrapper holding `reset_controller_dev` and `regmap`.
- `struct meson8b_nb_data` and `meson8b_cpu_clk_notifier_cb()`: manage CPU clock parent switching around rate changes.
- `meson8_hw_clks[]`, `meson8b_hw_clks[]`, and `meson8m2_hw_clks[]`: per-SoC sparse provider tables.

## Control flow
1. Static definitions describe roots first: fixed/system/video/general PLLs, MPLLs, and derived fixed-factor clocks.
2. The tree expands into subsystem composites for MPEG `clk81`, CPU clocking, NAND, display/video, transport clocks, and many peripheral gates.
3. Reset support is implemented separately through `meson8b_clk_reset_update()`, which interprets active-low versus active-high reset semantics before updating one bit in the register map.
4. `meson8b_clkc_init_common()` is the central init path used by Meson8, Meson8b, and Meson8m2:
   - fetch parent HHI regmap from the DT parent syscon;
   - allocate and register reset controller;
   - register each non-NULL clock from the chosen hardware table with `of_clk_hw_register()`;
   - wire a notifier on `cpu_scale_out_sel` so CPU rate changes temporarily switch `cpu_clk` to the xtal-safe path before reparenting back.
5. `of_clk_add_hw_provider()` publishes the clock provider.
6. `CLK_OF_DECLARE_DRIVER()` hooks the three compatibles directly into early OF clock initialization instead of the platform-driver model used by newer files.

## Dependencies
- Internal headers: `clk-regmap.h`, `meson-clkc-utils.h`, `clk-pll.h`, `clk-mpll.h`.
- Kernel frameworks: common clock framework, OF early clock init, syscon/regmap, reset controller framework, notifier chain, slab allocation.
- DT bindings: `dt-bindings/clock/meson8b-clkc.h` and `dt-bindings/reset/amlogic,meson8b-clkc-reset.h`.

## Integration points
- Exposes clock IDs to DT consumers for three related SoC families through family-specific hardware tables.
- Shares `meson_clk_hw_get()` with the newer utility layer even though registration is hand-rolled here.
- CPU clock changes interact with the notifier and parent mux layout; cpufreq or other rate-changing clients depend on that sequencing to avoid instability.
- Reset consumers use the same DT node as the clock provider because reset registration occurs inside the common init path.

## Risks
- This is a large legacy driver with early-init behavior, custom registration flow, and hand-managed notifier logic; it is more fragile than the newer `meson-clkc-utils` platform model.
- The notifier comment explicitly says the CPU mux programming sequence is a workaround pending a coordinated clock-rates mechanism.
- Several comments note incomplete parent knowledge or skipped parent options, including `clk81` and NAND muxes.
- Reset polarity varies per line; a wrong `active_low` flag would invert semantics.
- The file maintains three large sparse hardware arrays; keeping binding IDs synchronized is error-prone.

## Test/build signals
- Build signal: this file exercises a broad slice of Meson clock helper APIs and legacy OF clock registration paths.
- Boot signal: because `CLK_OF_DECLARE_DRIVER()` runs early, failures here can break core clocks before normal driver probe.
- Runtime signal: CPU rate changes are a high-value validation area because they exercise notifier-controlled reparenting and critical clock flags.
- Functional signal: reset provider registration, clock provider registration, and sparse ID resolution all need to work for Meson8, Meson8b, and Meson8m2 compatibles.
