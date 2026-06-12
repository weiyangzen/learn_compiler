# Research: sources/linux/drivers/clk/rockchip/gate-link.c

## Purpose
This file implements late-registered Rockchip “linked gate” clocks. These are simple gate clocks that must be associated with another clock through runtime PM so the linked upstream clock is managed together with the local gate device.

## Important APIs/data structures
- `rk_clk_gate_link_register()`: registers a gate clock from one `rockchip_clk_branch` descriptor and stores it in the provider lookup table.
- `rk_clk_gate_link_probe()`: probe path for the synthetic `rockchip-gate-link-clk` platform device.
- `struct rockchip_gate_link_platdata`: platform data contract from `clk.h`, carrying the provider context and branch descriptor.
- `rk_clk_gate_link_pm_ops`: runtime PM hooks using `pm_clk_suspend`/`pm_clk_resume`.
- `rk_clk_gate_link_driver`: core platform driver registered at `core_initcall` time.

## Control flow
- `clk.c` creates a platform device for `branch_linked_gate` entries through `rockchip_clk_register_gate_link()`.
- Probe retrieves `rockchip_gate_link_platdata`, enables runtime PM, and creates a PM clock container with `devm_pm_clk_create()`.
- It resolves the linked upstream clock from the provider lookup table via `rockchip_clk_get_lookup()`, then attaches it to PM with `pm_clk_add_clk()`.
- Only after the PM dependency is established does it register the visible gate clock with `clk_register_gate()`.
- If registration fails, the code removes the PM clock link before returning.

## Dependencies
- Linux clock framework, platform device support, PM clock helpers, runtime PM, and property/device helpers.
- Rockchip provider state from `clk.h` and clock lookups populated by `clk.c`.

## Integration points
- Consumed only for `branch_linked_gate` descriptors emitted by Rockchip SoC clock drivers.
- Expects `rockchip_clk_register_late_branches()` in `clk.c` to instantiate the platform device with valid platform data.
- Publishes the final gate into the provider lookup table so DT consumers can acquire it normally.

## Risks
- Probe assumes `linked_clk_id` resolves to a previously registered clock; ordering bugs can break registration.
- Missing platform data is fatal and indicates misuse by the producer in `clk.c`.
- Because this path relies on runtime PM, suspend/resume issues can manifest as clock enable failures rather than simple registration errors.

## Test/build signals
- Build signal is straightforward: all PM clock and runtime PM symbols must be available.
- Runtime signals include successful core-init driver registration, successful late platform-device probe, and proper suspend/resume handling for linked clocks.
- Error paths are surfaced through `dev_err_probe()` or immediate failure returns during probe.
