# Research: sources/linux/drivers/clk/ti/interface.c

## Purpose
This file registers TI interface clocks, which are OMAP clocks controlled through the default gate path but typically use interface-clock-specific idle behavior and, for some compatibles, specialized IDLEST handling.

## Important APIs/data structures
- `ti_interface_clk_ops`: standalone `clk_ops` combining `omap2_init_clk_clkdm`, `omap2_dflt_clk_enable`, `omap2_dflt_clk_disable`, and `omap2_dflt_clk_is_enabled`.
- `_register_interface()`: allocates and registers a `clk_hw_omap` with the requested `clk_hw_omap_ops`.
- `_of_ti_interface_clk_setup()`: common DT parsing and provider setup helper.
- Several `CLK_OF_DECLARE` wrappers for compatible-specific ops selection, including `"ti,omap3-interface-clock"`, `"ti,omap3-no-wait-interface-clock"`, `"ti,omap3-hsotgusb-interface-clock"`, and `"ti,omap2430-interface-clock"`.

## Control flow
Each setup wrapper selects a `clk_hw_omap_ops` instance, then `_of_ti_interface_clk_setup()` resolves the enable register and bit, fetches the single parent, derives the clock name, and calls `_register_interface()`. Successful registration is followed by `of_clk_add_provider()`.

Runtime behavior is inherited from the default gate helpers, while the per-compatible `clk_hw_omap_ops` object controls idle/wait semantics.

## Dependencies
- Default gate behavior from `clkt_dflt.c`.
- Clockdomain initialization from `clockdomain.c`.
- Interface-specific wait helpers from `clkt_iclk.c`.
- Platform-specific wait ops declared in other TI clock code or headers.

## Integration points
- DT nodes with OMAP interface-clock compatibles are resolved here.
- These clocks can later be attached to clockdomains and participate in the same idle/wait machinery as gate clocks.

## Risks
- Parent resolution is mandatory; missing parents abort registration.
- Correct behavior depends heavily on choosing the right `clk_hw_omap_ops` variant for each compatible.
- The file is gated by config options for some compat strings, so unsupported builds may silently omit specialized variants.

## Test/build signals
- Build signal: multiple `CLK_OF_DECLARE` entries expose the supported compatible strings.
- Runtime signal: interface clocks should wait for module readiness only when using the wait-capable ops variants.
