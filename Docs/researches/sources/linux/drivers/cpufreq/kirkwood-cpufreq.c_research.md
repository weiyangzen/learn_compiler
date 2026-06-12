# Research: sources/linux/drivers/cpufreq/kirkwood-cpufreq.c

## Purpose
This file implements a simple cpufreq driver for Marvell Kirkwood SoCs by switching the CPU's parent clock between the normal CPU clock and a DDR-derived low-power clock.

## Important APIs/data structures
- Global `priv` stores the three clocks (`cpu_clk`, `ddr_clk`, `powersave_clk`), the interrupt-control MMIO base, and the device pointer.
- `kirkwood_freq_table[]` is a two-entry cpufreq table whose `driver_data` values encode `STATE_CPU_FREQ` and `STATE_DDR_FREQ`.
- `struct cpufreq_driver kirkwood_cpufreq_driver` wires the driver into cpufreq with `.get`, `.target_index`, `.verify`, and `.init`.

## Control flow
- `kirkwood_cpufreq_probe()` maps the platform resource, fetches the CPU device tree node, looks up and enables the three named clocks, fills the frequency table from actual clock rates, and registers the cpufreq driver.
- `kirkwood_cpufreq_cpu_init()` calls `cpufreq_generic_init()` with the two-state table and a fixed 5000 ns transition latency.
- `kirkwood_cpufreq_target()` disables local IRQs, blocks CPU software interrupts in the MMIO register, switches `powersave_clk`'s parent to either `cpu_clk` or `ddr_clk`, executes `cpu_do_idle()` to let hardware complete the transition, then restores interrupt state.
- `kirkwood_cpufreq_remove()` unregisters the driver and disables all prepared clocks.

## Dependencies
- Linux clock framework, cpufreq core, OF clock lookup, platform resource mapping, and ARM idle support via `cpu_do_idle()`.
- Device tree must provide `cpu_clk`, `ddrclk`, and `powersave` clock names on the CPU node.

## Integration points
- Integrates as a `platform_driver` named `kirkwood-cpufreq`.
- Uses the standard cpufreq generic table verifier and getter.
- Relies on a SoC-specific interrupt-control register block exposed as platform resource 0.

## Risks
- The driver assumes only two valid parent clocks and no intermediate voltage handling.
- Frequency switching occurs with IRQs disabled and uses `cpu_do_idle()`, so incorrect register or clock wiring can stall the CPU.
- Global singleton state means the implementation is not structured for multiple independent instances.

## Test/build signals
- Build signal is straightforward: few conditionals and a standard `module_platform_driver()`.
- Runtime failure paths are explicit for missing resources, device tree nodes, or clocks.
- Useful validation points are the populated frequency table values and successful clock-parent changes during target transitions.
