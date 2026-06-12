# Research: sources/linux/drivers/clk/ti/clk-7xx.c

## Purpose
This is the large DRA7 SoC clock description file. It primarily encodes DRA7 `clkctrl` register topology, subclock mux/divider metadata, DT alias mappings, and a DRA7-specific boot init sequence that programs key DPLLs and enables one DSS-related clock.

## Important APIs/data structures
- Many `omap_clkctrl_reg_data[]` arrays such as `dra7_mpu_clkctrl_regs[]`, `dra7_ipu_clkctrl_regs[]`, `dra7_l4per_clkctrl_regs[]`: declarative tables describing module-level parents and flags.
- Many `omap_clkctrl_bit_data[]` arrays and parent-name arrays: declarative subclock descriptions for muxes/dividers embedded in clkctrl registers.
- `dra7_clkctrl_data[]`: master address map used by `clkctrl.c`.
- `dra7xx_clks[]`: large alias table mapping logical names to clkctrl-generated names like `l4per-clkctrl:0038:8`.
- `DRA7_DPLL_GMAC_DEFFREQ` and `DRA7_DPLL_USB_DEFFREQ`: boot-time target frequencies.
- `dra7xx_dt_clk_init()`: active SoC init function.

## Control flow
Most of the file is data-only. At runtime, `clkctrl.c` selects `dra7_clkctrl_data` based on compatible strings and instantiates the module and subclock objects described here.

`dra7xx_dt_clk_init()` performs the active bootstrap path:
1. Register DT aliases from `dra7xx_clks[]`.
2. Disable autoidle globally for OMAP clocks.
3. Add generic aliases.
4. Look up `dpll_gmac_ck`, `dpll_usb_ck`, and `dpll_usb_m2_ck` and set them to fixed default frequencies.
5. Look up `dss_deshdcp_clk` and prepare/enable it.

This function returns the final status from the last clock operation, so earlier failures may be logged but not dominate the returned code.

## Dependencies
- Shared TI clock framework in `clock.h`, especially alias registration and autoidle control.
- `clkctrl.c`, which consumes `dra7_clkctrl_data`.
- DRA7 binding constants from `dt-bindings/clock/dra7.h`.
- DPLL implementation files for `clk_set_rate()` support on the named DPLL clocks.

## Integration points
- Every `ti,clkctrl` node on DRA7 depends on this file’s address tables.
- `clkctrl.c` synthesizes mux/divider/gate child clocks from the bit metadata embedded here.
- Boot-time consumers of GMAC, USB, MMC, QSPI, UART, DSS, ATL, and PCIe clocks indirectly rely on the register tables and aliases defined here.

## Risks
- The file is heavily declarative and dense; a wrong parent name, offset, or bit index can miswire clocks with little local validation.
- Alias names in `dra7xx_clks[]` are tightly coupled to the generated naming format from `clkctrl.c`; naming-compatibility changes can break lookups.
- `dra7xx_dt_clk_init()` hard-codes default DPLL programming, which can conflict with board-specific expectations if reused blindly.

## Test/build signals
- Build signal: use of `dt-bindings/clock/dra7.h` and exported `dra7_clkctrl_data`.
- Runtime signal: no boot errors from `clk_set_rate()` for GMAC and USB DPLLs.
- Runtime signal: generated names such as `ipu1-clkctrl:0000:24` must resolve for alias registration to succeed.
