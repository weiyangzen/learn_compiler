# Research: sources/linux/drivers/bus/tegra-aconnect.c

## Purpose

This file implements the NVIDIA Tegra ACONNECT bus driver. It is a simple clock-gated parent bus that enables the APE and APB-to-APE clocks via runtime PM and populates child devices under the ACONNECT node.

## Important APIs/Data Structures

- `struct tegra_aconnect` stores the two required clocks, `ape_clk` and `apb2ape_clk`.
- `tegra_aconnect_probe()` acquires clocks, enables runtime PM, stores private data, and populates child nodes.
- `tegra_aconnect_runtime_resume()` and `tegra_aconnect_runtime_suspend()` are the key PM operations that gate the two clocks.
- `tegra_aconnect_pm_ops` also forwards system-sleep transitions through `pm_runtime_force_suspend()` and `pm_runtime_force_resume()`.

## Control Flow

- Probe requires an OF node, allocates private state, resolves the `ape` and `apb2ape` clocks, enables runtime PM, and populates children with `of_platform_populate()`.
- Runtime resume enables `ape_clk` first and then `apb2ape_clk`, unwinding the first if the second fails.
- Runtime suspend disables both clocks.
- Remove only disables runtime PM; there is no explicit depopulation or manual clock cleanup because runtime PM owns the clock state.

## Dependencies

- Clock framework for the two parent bus clocks.
- Runtime PM and noirq system-sleep PM forwarding.
- OF child population.

## Integration Points

- Child audio/APE-related devices beneath the ACONNECT node rely on this bus to expose the platform hierarchy and keep the interconnect clocks running when active.
- Runtime PM for the parent bus effectively controls whether children can access the underlying fabric.

## Risks

- Probe ignores the return value from `of_platform_populate()`, so child-enumeration issues do not fail the bus bind.
- Remove does not depopulate children explicitly; it assumes normal device-model teardown ordering handles the subtree.
- The driver is intentionally minimal and only suitable for buses whose entire enable model is “turn these two clocks on.”

## Test/Build Signals

- Build signal: module registration via `module_platform_driver(tegra_aconnect_driver)`.
- Runtime signal: PM transitions should align exactly with the two clock enable/disable operations.
- Integration signal: child nodes under `nvidia,tegra210-aconnect` should appear after probe.
- Failure signal: missing `ape` or `apb2ape` clocks abort probe immediately.
