# Research: sources/linux/drivers/perf/fsl_imx8_ddr_perf.c

## Purpose
`fsl_imx8_ddr_perf.c` provides the perf PMU driver for NXP/Freescale i.MX8 DDR and DB performance monitor blocks. It exposes DDR controller events, AXI-ID and port/channel filtering capabilities, interrupt-driven overflow handling, and per-instance PMU registration for multiple SoC variants.

## Important APIs/data structures
- `struct fsl_ddr_devtype_data` describes per-compatible quirks, optional userspace identifier, and DDR versus DB PMU type.
- `struct ddr_pmu` holds the perf PMU, MMIO base, owner CPU, hotplug state, event slots for four counters, IRQ, instance ID, device type data, and active counter count.
- Event ABI exposes `event` in `config`, AXI ID/mask in `config1`, and AXI port/channel in `config2`.
- Sysfs groups expose events, format, cpumask, filter capability bits under `caps`, and optional `identifier`.
- Core callbacks are `ddr_perf_event_init`, `ddr_perf_event_add`, `ddr_perf_event_start`, `ddr_perf_event_stop`, `ddr_perf_event_del`, `ddr_perf_event_update`, and the IRQ handler.

## Control flow
Probe maps the MMIO resource, enables all clocks, selects device type data from devicetree, allocates either a DDR or DB instance ID, sets up a dynamic CPU hotplug state, requests the overflow IRQ, sets IRQ affinity, and registers a named PMU such as `imx8_ddr0` or `imx8_db0`. Event init rejects sampling, task-bound and mixed-PMU groups, then enforces compatible AXI filter values for filtered events on filter-capable SoCs. Add validates group filter compatibility, programs AXI filter registers for events `0x41` and `0x42`, allocates counter 0 only for cycles and counters 1-3 for other events, and optionally starts. Start enables the event counter and keeps the dedicated cycle counter running while any event is active. IRQ handling stops the cycle counter, updates all active events, clears counters, and re-enables the cycle counter.

## Dependencies
The driver depends on devicetree matching, platform MMIO resources, bulk clock enablement, IRQ APIs, perf core, CPU hotplug, IDA allocation, and NXP i.MX8 DDR/DB PMU register definitions. It is selected by the broader perf driver build and devicetree compatible strings.

## Integration points
Devicetree compatible strings select quirks for i.MX8, i.MX8M, i.MX8MQ/MM/MN/MP, and i.MX8DXL DDR/DB blocks. Userspace consumes event aliases and filter capability sysfs files. CPU hotplug migrates perf contexts and IRQ affinity when the owner CPU goes offline.

## Risks
- Filter handling differs across basic, enhanced, and port/channel-capable hardware; wrong quirk data can program the wrong registers.
- AXI mask values are inverted before writing hardware, which is easy to break if the ABI is changed.
- Event counters are cleared on every update, so missed IRQs or slow reads can lose overflow information.
- The cycle counter is used as an overflow pacing source for other counters; disabling or misallocating it affects all active events.
- The DB PMU intentionally exposes only a subset of events.

## Test/build signals
Build signals include successful compilation with platform, OF, clock, IRQ, and perf support. Runtime signals include `imx8_ddr*` or `imx8_db*` event-source devices, correct `caps/filter` values for the matched SoC, working `identifier` where available, rejected incompatible filter groups, and stable counts through cycle-counter overflow interrupts and CPU hotplug migration.
