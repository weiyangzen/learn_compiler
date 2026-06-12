# Research: sources/linux/drivers/clk/meson/gxbb-aoclk.c

## Purpose
This file defines the GXBB/GX-family always-on clock controller topology for the AO domain. It describes AO peripheral gates, the 32 KHz generation chain, RTC/CEC-related muxes, reset bit mappings, and the device match data consumed by the shared AO clock probe helper.

## Important APIs/data structures
- `struct clk_regmap`: used for every AO clock node, including gates, muxes, dividers, and read-only views into hardware state.
- `MESON_PCLK(...)`: macro from `meson-clkc-utils.h` that builds simple AO peripheral gate clocks such as `remote`, `i2c_master`, and UART clocks.
- `struct meson_clk_dualdiv_data` with `meson_clk_dualdiv_ops`: models the AO 32 KHz dual-divider block (`gxbb_ao_32k_div`) using register fields split across `AO_RTC_ALT_CLK_CNTL0/1`.
- `struct meson_aoclk_data gxbb_ao_clkc_data`: packages reset register metadata plus the `meson_clkc_data` hardware clock array for `meson_aoclkc_probe()`.
- `gxbb_ao_reset[]`: maps DT reset IDs from `gxbb-aoclkc.h` to bit positions in `AO_RTI_GEN_CNTL_REG0`.
- `gxbb_ao_hw_clks[]`: sparse clock ID to `clk_hw` lookup table exported through the common provider helper.

## Control flow
1. Static clock objects describe the AO tree from parents to leaves.
2. The 32 KHz path is layered as `ao_cts_oscin -> ao_32k_pre -> ao_32k_div -> ao_32k_sel -> ao_32k`.
3. `ao_cts_rtc_oscin` muxes between three external 32 KHz inputs and the internally generated `ao_32k`.
4. `ao_clk81` exposes a read-only mux between `"mpeg-clk"` and the RTC oscillator path; AO peripheral gates use `"mpeg-clk"` directly.
5. Platform matching binds `"amlogic,meson-gx-aoclkc"` to `gxbb_ao_clkc_data.clkc_data`.
6. `module_platform_driver()` routes probe into `meson_aoclkc_probe()` from `meson-aoclk.c`, which registers clocks and a reset controller using this file’s data tables.

## Dependencies
- Internal headers: `meson-aoclk.h`, `clk-regmap.h`, `clk-dualdiv.h`.
- Shared macros/helpers: `MESON_PCLK` from `meson-clkc-utils.h` through `meson-aoclk.h`.
- Kernel frameworks: platform bus, syscon/regmap, common clock framework, reset controller framework.
- DT bindings: `dt-bindings/clock/gxbb-aoclkc.h` and `dt-bindings/reset/gxbb-aoclkc.h`.

## Integration points
- Consumed by `meson_aoclkc_probe()` via the `of_device_id` `.data` pointer.
- Exports AO clocks to DT consumers through the shared `meson_clk_hw_get()` provider path.
- Supplies reset mappings for AO peripherals through the reset controller registered in the helper.
- Relies on firmware-provided external parents such as `"xtal"`, `"mpeg-clk"`, and `"ext-32k-[0-2]"`.

## Risks
- `ao_cts_cec` uses a fake `"fixme"` parent to force CCF parent queries; that workaround is intentionally fragile and depends on CCF behavior remaining compatible.
- Several clocks are read-only views (`clk_regmap_gate_ro_ops`, `clk_regmap_mux_ro_ops`), so software cannot correct bootloader-programmed bad state.
- The dual-divider 32 KHz table is hard-coded to a single known-good configuration; unsupported silicon variants may need different parameters.
- Reset handling is edge-style via `regmap_write(..., BIT(...))`, so an incorrect reset bit map would pulse the wrong hardware line.

## Test/build signals
- Build signals: this file must compile with Meson clock support, AO clock bindings, and `clk-dualdiv` support enabled.
- Probe signal: successful registration depends on a parent syscon regmap and a matching AO clock controller node.
- Runtime signal: DT consumers should be able to request clock IDs listed in `gxbb_ao_hw_clks[]` and reset IDs listed in `gxbb_ao_reset[]`.
- Sanity indicators: `"ao_clk81"` and the 32 KHz chain are central validation points because they exercise mux, gate, and dual-divider registration together.
