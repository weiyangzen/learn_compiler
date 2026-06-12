# Research: sources/linux/drivers/clk/ti/clkctrl.c

## Purpose
This file implements the TI `ti,clkctrl` provider used on OMAP4+, AM3/AM4, DRA7, and TI81xx devices. It turns declarative `omap_clkctrl_data` tables into module clocks plus optional subclocks (gates, muxes, dividers), manages modulemode enable/disable transitions, provides phandle translation, and exposes standby state queries.

## Important APIs/data structures
- `struct omap_clkctrl_provider`: provider runtime state with MMIO base, generated clock list, and derived clockdomain name.
- `struct omap_clkctrl_clk`: records a registered clock together with its register and bit offsets for phandle translation.
- Timeout helpers `_omap4_is_ready()`, `_omap4_is_idle()`, `_omap4_is_timeout()`.
- Module ops: `_omap4_clkctrl_clk_enable()`, `_omap4_clkctrl_clk_disable()`, `_omap4_clkctrl_clk_is_enabled()`.
- Registration helpers: `_ti_clkctrl_clk_register()`, `_ti_clkctrl_setup_gate()`, `_ti_clkctrl_setup_mux()`, `_ti_clkctrl_setup_div()`, `_ti_clkctrl_setup_subclks()`.
- Provider path: `_ti_omap4_clkctrl_setup()` plus `_ti_omap4_clkctrl_xlate()`.
- `ti_clk_is_in_standby()`: exported query for `STBYST`.

## Control flow
Early DT matching through `CLK_OF_DECLARE(..., "ti,clkctrl", ...)` calls `_ti_omap4_clkctrl_setup()`. That function:
1. Reads the controller address.
2. Selects a SoC-specific `omap_clkctrl_data` table based on machine compatibility.
3. Derives a clockdomain name from `clock-output-names`, `compatible`, or fallback naming rules.
4. Iterates each `omap_clkctrl_reg_data` entry, creating a top-level module clock and any subclocks declared in `bit_data`.
5. Registers an OF clock provider with `_ti_omap4_clkctrl_xlate()`.

At runtime, enabling a module clock writes `MODULEMODE_SWCTRL` or `MODULEMODE_HWCTRL`, then polls IDLEST until the module becomes functional unless `CLKF_NO_IDLEST` is set. Disable clears modulemode and polls until disabled.

Subclocks are generated on the fly from the declarative bit metadata, delegating gate/mux/divider behavior to shared TI clock ops.

## Dependencies
- SoC table exports from files like `clk-7xx.c`, `clk-814x.c`, and `clk-816x.c`.
- Shared registration and feature helpers from `clk.c`.
- Shared gate, mux, divider, and clockdomain logic from other TI clock files.
- `clock.h` definitions for `omap_clkctrl_*` structures and flag bits.

## Integration points
- This is the main consumer of per-SoC `omap_clkctrl_data` arrays.
- Alias tables in SoC files often refer to generated clkctrl names, coupling this file’s naming logic to `ti_dt_clocks_register()`.
- Device drivers request these clocks through OF phandles translated by `_ti_omap4_clkctrl_xlate()`.

## Risks
- Naming compatibility is subtle. Legacy and modern modes generate different names, and alias files depend on those exact strings.
- Polling logic handles early boot and suspended timekeeping specially; mistakes here can deadlock enable/disable paths.
- Subclock generation assumes `bit_data` arrays are correct; bad metadata yields syntactically valid but semantically wrong clocks.

## Test/build signals
- Build signal: compiled provider is activated by `CLK_OF_DECLARE("ti,clkctrl", ...)`.
- Runtime signal: clock consumer phandles with two cells should resolve through `_ti_omap4_clkctrl_xlate()`.
- Runtime signal: boot logs should not show `failed to enable` / `failed to disable` from module clocks.
