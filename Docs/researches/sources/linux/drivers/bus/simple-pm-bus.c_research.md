# Research: sources/linux/drivers/bus/simple-pm-bus.c

## Purpose

This file provides a generic “simple power-managed bus” platform driver. It exists to populate child devices under otherwise transparent bus nodes while automatically managing the parent bus clocks through runtime PM and system-sleep PM hooks.

## Important APIs/Data Structures

- `struct simple_pm_bus` stores the bulk clock array and count returned by `devm_clk_bulk_get_all()`.
- `simple_pm_bus_probe()` handles transparent-bus matching rules, clock discovery, runtime PM enablement, and child-node population.
- `simple_pm_bus_runtime_resume()` and `simple_pm_bus_runtime_suspend()` gate the bulk clock enable/disable operations.
- `simple_pm_bus_suspend()` and `simple_pm_bus_resume()` forward system-sleep transitions to forced runtime PM state changes when a `simple_pm_bus` instance exists.
- `simple_pm_bus_of_match[]` combines the generic `simple-pm-bus` binding with several transparent bus compatibles and a few SoC-specific bus nodes.

## Control Flow

- Probe first short-circuits when the device is bound through `driver_override`, because in that case the caller only wants binding and not the bus-management behavior.
- It then checks OF match specificity: if the node matched one of the transparent-bus entries through a less-specific compatible, the driver returns early or fails to avoid stealing devices from more specific drivers.
- For a real managed-bus instance, probe allocates `struct simple_pm_bus`, gathers all parent clocks in bulk, stores the private data, enables runtime PM, and populates OF children.
- Runtime resume enables every clock in the bulk array; runtime suspend disables them all.
- System suspend/resume force runtime PM transitions only when the private bus structure exists. Remove disables runtime PM for managed instances but no-ops for override or transparent-only matches.

## Dependencies

- Bulk clock framework.
- OF matching and child population helpers.
- Runtime PM and system-sleep PM glue.

## Integration Points

- Any DT node marked `simple-pm-bus` can rely on this file to both populate its children and keep the parent clocks active only while needed.
- Transparent-bus compatibles such as `simple-bus`, `simple-mfd`, `isa`, and `arm,amba-bus` use the match-data logic to avoid incorrectly binding unless this driver is the most specific match.
- Child devices inherit the populated platform hierarchy under the PM-managed parent.

## Risks

- The specificity logic is subtle: an incorrect compatible ordering in DT can cause the driver to return `-ENODEV` or to skip PM behavior unexpectedly.
- `of_platform_populate()` return value is ignored in probe, so child-population failures do not fail the bus bind.
- The driver assumes all parent clocks can be bulk-enabled together; hardware with more nuanced sequencing requirements needs a dedicated bus driver instead.

## Test/Build Signals

- Build signal: module registration via `module_platform_driver(simple_pm_bus_driver)` plus PM-ops wiring.
- Runtime signal: successful runtime suspend/resume should directly correlate with parent clock disable/enable.
- Integration signal: child devices under `simple-pm-bus` nodes should appear after probe.
- Specificity signal: nodes with more specific compatibles should still bind to their dedicated drivers rather than this generic bus.
