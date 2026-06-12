# Research: sources/linux/drivers/clk/clk-wm831x.c

## Purpose
This platform driver exposes the clocking features of the WM831x PMIC to the Linux common clock framework. It models three logical clocks: a 32.768 kHz crystal source, an FLL that only supports the PMIC’s AUTO mode frequencies, and a `clkout` pin that can be sourced from either the FLL or the crystal.

## Important APIs and Data Structures
- `struct wm831x_clk`: aggregates the parent `struct wm831x *`, three `clk_hw` instances (`xtal_hw`, `fll_hw`, `clkout_hw`), and cached crystal-enable state.
- WM831x register access helpers from the MFD core:
  - `wm831x_reg_read`
  - `wm831x_set_bits`
  - `wm831x_reg_unlock`
  - `wm831x_reg_lock`
- Static rate table `wm831x_fll_auto_rates[]`: the supported AUTO-mode FLL output frequencies.
- CCF ops:
  - `wm831x_xtal_ops` only report preparation state and fixed rate.
  - `wm831x_fll_ops` manage enable/disable, AUTO-mode rate selection, and parent reporting.
  - `wm831x_clkout_ops` manage output enable and parent switching.

## Control Flow
- `wm831x_clk_probe()` is invoked by a simple platform driver named `wm831x-clk`.
- Probe sequence:
  1. Fetch the parent WM831x MFD instance from `pdev->dev.parent`.
  2. Allocate `wm831x_clk`.
  3. Read `WM831X_CLOCK_CONTROL_2` once to cache whether the XTAL is enabled; the comment notes this bit can only be set via OTP/InstantConfig.
  4. Register the `xtal` clock.
  5. Register the `fll` clock with parents `xtal` and `clkin`.
  6. Register the `clkout` clock with parents `fll` and `xtal`.
- Runtime behavior:
  - The crystal clock is read-only from Linux’s perspective and simply reports either `32768` Hz or `0`.
  - FLL enable/disable toggles `WM831X_FLL_ENA`; enabling waits 2-3 ms for the new frequency to settle.
  - FLL rate changes are limited to the predefined AUTO rates and are rejected while the FLL is enabled (`CLK_SET_RATE_GATE` plus explicit `-EPERM`).
  - `clkout` prepare/unprepare unlock the PMIC register bank, toggle `WM831X_CLKOUT_ENA`, then relock it.
  - Parent selection for both FLL and `clkout` is inferred from control registers.

## Dependencies
- Linux common clock framework and platform-driver core.
- WM831x MFD core definitions and register access routines from `<linux/mfd/wm831x/core.h>`.
- Delay support through `usleep_range()` for FLL settling.

## Integration Points
- This driver is not a standalone bus driver; it depends on the WM831x parent device already being instantiated and storing the PMIC pointer as driver data.
- The exported clock names are fixed literals: `xtal`, `fll`, and `clkout`.
- The `fll` clock references an external parent name `clkin`, so integration assumes another provider may supply that clock if non-crystal sourcing is desired.

## Risks
- The driver only supports AUTO mode FLL frequencies. If the PMIC is configured for a different mode, `wm831x_fll_recalc_rate()` logs an error and returns `0`.
- `xtal_ena` is cached once at probe because software cannot toggle it. If hardware state later changes unexpectedly, the `xtal` clock model will be stale.
- Error handling on register read failures often returns a truthy prepared/enabled result to avoid unsafe disable sequences; that is conservative but can mask hardware faults.
- `clkout` register writes require unlock/lock sequencing. Any missed relock in future edits would be a PMIC integrity issue.

## Test/Build Signals
- Build integration is through `module_platform_driver(wm831x_clk_driver)` and `MODULE_ALIAS("platform:wm831x-clk")`.
- There are no selftests in the file; validation is mostly probe success and correct PMIC register read/write behavior.
- The source contains direct error logs for failed register access and critical logs for enable/disable failures, which are the main runtime diagnostics.
- `CLK_SET_RATE_GATE` on the FLL is a strong API-level signal that rate changes must happen while the clock is disabled.
