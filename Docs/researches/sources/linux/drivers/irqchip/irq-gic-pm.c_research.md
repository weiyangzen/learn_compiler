# Research: sources/linux/drivers/irqchip/irq-gic-pm.c

## Purpose
`irq-gic-pm.c` wraps an ARM GIC child controller with runtime power-management and clock handling, used for NVIDIA Tegra AGIC-style GIC-400 instances.

## Important APIs/Data Structures
- `struct gic_clk_data` lists required clock IDs.
- `struct gic_chip_pm` stores GIC chip data, clock metadata, and bulk clock handles.
- `gic_runtime_resume()` enables clocks and restores GIC state after first initialization.
- `gic_runtime_suspend()` saves GIC state and disables clocks.
- `gic_probe()` wires clocks, runtime PM, and child GIC initialization.

## Control Flow
Probe reads match data, maps the parent IRQ, allocates clock descriptors, gets clocks, enables runtime PM, resumes the device to power clocks, calls `gic_of_init_child()` to initialize the child GIC, then drops the runtime PM reference. Later runtime suspend saves distributor and CPU state before disabling clocks; runtime resume enables clocks and restores state once `chip_data` exists.

## Dependencies
The file depends on platform driver infrastructure, clock bulk APIs, runtime PM, OF matching, parent IRQ parsing, and public ARM GIC save/restore/child-init helpers.

## Integration Points
The platform driver matches `nvidia,tegra210-agic`. It delegates actual interrupt-controller setup to `gic_of_init_child()` and uses `gic_dist_save/restore()` plus `gic_cpu_save/restore()`.

## Risks
The first runtime resume intentionally skips restore because `chip_data` is still NULL. Probe failures must dispose the parent IRQ and unwind runtime PM. Missing clock match data prevents binding.

## Test/Build Signals
Runtime signals include `GIC IRQ controller registered`, balanced runtime PM references, clocks enabled around active use, and preserved interrupt state across runtime/system suspend.
