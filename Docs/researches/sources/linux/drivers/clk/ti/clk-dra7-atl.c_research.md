# Research: sources/linux/drivers/clk/ti/clk-dra7-atl.c

## Purpose
This file implements the DRA7 ATL (Audio Tracking Logic) clock driver. It provides per-ATL-instance `clk_hw` objects, rate calculation via a programmable divider, deferred activation before the platform driver binds, and a platform driver that connects the abstract clocks to ATL MMIO registers and per-instance DT configuration.

## Important APIs/data structures
- `struct dra7_atl_desc`: per-clock state holding `clk_hw`, cached divider, mux configuration, probe state, and enable state.
- `struct dra7_atl_clock_info`: shared runtime state with `device *`, MMIO base, and back-pointers.
- `atl_clk_ops`: implements enable/disable/is_enabled/recalc/determine/set_rate.
- `of_dra7_atl_clock_setup()`: `CLK_OF_DECLARE` path that registers ATL child clocks before the ATL device driver probes.
- `of_dra7_atl_clk_probe()`: platform probe that maps registers, finds clocks from `ti,provided-clocks`, applies DT `atlN` child configuration, and attaches runtime state.
- `dra7_atl_clk_driver`: builtin platform driver for `"ti,dra7-atl"`.

## Control flow
Clock registration happens early through `of_dra7_atl_clock_setup()`. Each ATL output clock is registered with one parent and `CLK_IGNORE_UNUSED`, but only stores abstract state at that point.

Later, the platform driver probe runs for the ATL IP block. It maps MMIO, enables runtime PM, sets `PCLKMUX`, resolves each provided clock from `ti,provided-clocks`, and attaches the shared `cinfo` plus instance id to the corresponding `dra7_atl_desc`.

If an `atlN` child node supplies `bws` and `aws`, probe programs those mux registers and marks the instance valid. If the clock had been enabled before probe, the probe path replays `atl_clk_enable()` so hardware state catches up with cached state.

At runtime, `atl_clk_set_rate()` caches a divider, `atl_clk_enable()` writes it to `ATLCR` and asserts `SWEN`, and `atl_clk_disable()` clears `SWEN`.

## Dependencies
- Common clock framework registration via `of_ti_clk_register()`.
- Runtime PM (`pm_runtime_get_sync()` / `pm_runtime_put_sync()`).
- OF clock provider resolution through `of_clk_get_from_provider()`.
- DRA7-specific consumers that reference `"ti,dra7-atl-clock"` and `"ti,dra7-atl"`.

## Integration points
- The file bridges two phases: early clock-provider creation and later platform-driver-backed hardware activation.
- `clk-7xx.c` references ATL-generated names in DRA7 clkctrl parent lists.
- Audio components can use ATL clocks before the ATL platform probe; the driver preserves that by caching `enabled` and replaying it on probe.

## Risks
- `atl_clk_enable()` sets `enabled = true` even when the device is not yet probed, so software-visible enable state may temporarily diverge from hardware state.
- Probe assumes `ti,provided-clocks` order matches `DRA7_ATL_INSTANCES`.
- Missing `bws`/`aws` configuration only warns indirectly; the clock can still be enabled with default state.

## Test/build signals
- Build signal: dual registration paths are visible through `CLK_OF_DECLARE` plus `builtin_platform_driver`.
- Runtime signal: probe should configure `PCLKMUX` and discover four provided clocks.
- Runtime signal: enabling an ATL clock before probe should still lead to hardware enable once probe completes.
