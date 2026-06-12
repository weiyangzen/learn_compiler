# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/pll.c

## Purpose
This file implements generic DSS PLL registration, enable/disable, configuration, calculation helpers, and low-level configuration writers for type-A and type-B DSS PLL register layouts.

## Important APIs/data structures
Public APIs include `dss_pll_register()`, `dss_pll_unregister()`, `dss_pll_find()`, `dss_pll_enable()`, `dss_pll_disable()`, `dss_pll_set_config()`, `dss_pll_hsdiv_calc()`, `dss_pll_calc()`, `dss_pll_wait_reset_done()`, `dss_pll_write_config_type_a()`, and `dss_pll_write_config_type_b()`. State is a fixed `dss_plls[4]` registry. Key structures are `struct dss_pll`, `struct dss_pll_hw`, and `struct dss_pll_clock_info`.

## Control flow
Registration places a PLL in the first free registry slot; find searches by name. Enable prepares the input clock, enables an optional regulator, and calls the PLL-specific enable op; disable reverses that and clears cached clock info. Config delegates to the PLL-specific writer and caches the applied info. Calculation helpers iterate valid divider/multiplier ranges and call user callbacks until a satisfactory candidate is found. Type-A and type-B writers program divider/multiplier/frequency-selection registers, assert `PLL_GO`, wait for GO clear and lock status, then enable output clocks or HSDIVs as needed.

## Dependencies
The file depends on Linux clocks, regulators, relaxed MMIO, scheduling timeouts, and DSS register bitfield macros from `dss.h`. HDMI PLL and DRA7 video PLL code register `struct dss_pll` instances and use these writers.

## Integration points
`hdmi_pll.c` uses type-B configuration and the generic registry. `video-pll.c` uses type-A configuration. Display output enable paths call `dss_pll_enable()` and `dss_pll_set_config()` after computing mode-specific clock info.

## Risks
The PLL registry has a hard-coded capacity of four and no locking. Type writers assume valid `cinfo` ranges; callers must calculate and validate values against hardware limits. Timeouts use polling and sleep loops, so bad hardware state can delay enable paths by hundreds of milliseconds. Type-A HSDIV ack masks depend on nonzero `mX[]` entries and hardware status bit layout.

## Test/build signals
Build requires DSS PLL structures and bitfield macros. Runtime signals include successful registration for HDMI/video PLLs, input clock/regulator enable, GO bit clearing, PLL lock status, HSDIV ack, and display clocks matching requested modes. Failure logs mention DSS DPLL GO not going down, cannot lock DSS DPLL, and HSDIV clock enable failures.
