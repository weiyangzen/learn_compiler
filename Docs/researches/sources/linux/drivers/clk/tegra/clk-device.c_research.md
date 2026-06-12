# Research: sources/linux/drivers/clk/tegra/clk-device.c

## Purpose
Implements a virtual Tegra clock device that synchronizes a power-domain performance state with clock-rate changes. It exists for clocks whose voltage/performance requirements must track their configured frequency through OPP and GENPD.

## Important APIs/data structures
- `struct tegra_clk_device`: wraps a notifier block, owning device, target `clk_hw`, and a mutex.
- `tegra_clock_set_pd_state()`: maps a rate to an OPP-required power-domain state.
- `tegra_clock_change_notify()`: clk notifier callback handling pre/post/abort rate transitions.
- `tegra_clock_sync_pd_state()`: initializes the power-domain state from the current clock rate.
- `tegra_clock_probe()`: main driver entry point.

## Control flow
Probe validates that the device is attached to a PM domain, allocates state, acquires the clock, initializes the Tegra core OPP table, registers a clock-rate notifier, and then synchronizes the PM domain performance state to the current clock rate. During later rate changes, the notifier raises the PM domain state before upward transitions, restores the old state on aborted transitions, and lowers the state after downward transitions. Suspend support forces runtime resume because Tegra GENPD cannot safely enable these clocks in NOIRQ phase.

## Dependencies
- CCF notifier support.
- OPP framework (`dev_pm_opp_*`) and Tegra core OPP helpers.
- Generic PM domains and runtime PM.

## Integration points
- Matches DT compatibles such as `nvidia,tegra20-sclk`, `nvidia,tegra30-pllc`, and related clock devices.
- Expects the parent clock driver to have already enabled runtime PM for the device.
- Couples clock rate changes to GENPD performance states via required OPP pstate metadata.

## Risks
- If the OPP table is incomplete, notifier callbacks can fail rate transitions.
- The code intentionally tolerates some overly high disabled-clock rates by falling back from ceil to floor OPP lookup, which avoids boot failures but may mask initialization oddities.
- Suspend behavior keeps the device resumed, trading simplicity for potentially higher suspend-time power usage.

## Test/build signals
- Built unconditionally in the Tegra clock core.
- Runtime success is visible in notifier registration, successful OPP table initialization, and correct PM domain performance-state tracking around rate changes.
- No dedicated tests; failures surface as probe errors or notifier warnings during clock transitions.
