# Research: sources/linux/drivers/perf/amlogic/meson_ddr_pmu_core.c

## Purpose
This file implements the shared perf PMU core for Amlogic DDR bandwidth monitors. It manages perf event lifecycle, sysfs attributes, device tree resource parsing, interrupt accumulation, CPU hotplug migration, and registration of the DDR PMU instance.

## Important APIs/Data Structures
- `struct ddr_pmu` wraps `struct pmu`, hardware `struct dmc_info`, accumulated `struct dmc_counter`, selected CPU, cpuhp state, and PMU metadata.
- Hardware-specific operations are called through `info.hw_info`: `enable`, `disable`, `irq_handler`, `get_counters`, and `set_axi_filter`.
- Perf callbacks include `meson_ddr_perf_event_init()`, `add`, `del`, `start`, `stop`, and `read`.
- Sysfs groups expose event aliases, dynamic format attributes, cpumask, and identifier.
- Public core entry points are `meson_ddr_pmu_create()` and `meson_ddr_pmu_remove()`.

## Control Flow
Probe through the hardware backend calls `meson_ddr_pmu_create()`. The core allocates state, parses matched hardware data and MMIO resources, requests the IRQ, fills format/event attributes, sets up CPU hotplug, registers the cpuhp instance, and registers the perf PMU. Event init rejects sampling and per-task modes, checks AXI filter counts, and pins events to the PMU CPU. Adding an event programs AXI filters from `config1` and `config2`; starting clears software counters and enables hardware. The IRQ handler asks the backend to acknowledge/read hardware counters, accumulates totals, and reenables one-shot timer operation if the PMU remains active.

## Dependencies
The core depends on the Amlogic SoC DDR PMU header for counter IDs and hardware structures, device tree match data supplied by a backend, platform MMIO/IRQ resources, perf PMU APIs, and CPU hotplug APIs.

## Integration Points
`meson_g12_ddr_pmu.c` supplies compatible-specific `struct dmc_hw_info` and calls the create/remove helpers. Users interact through perf event source sysfs, using `event`, `config1`, and `config2` format fields to select counters and AXI ports.

## Risks
`ddr_perf_events_attrs` and `ddr_perf_format_attr_group.attrs` are static globals filled per instance, which is simple but can be fragile if multiple incompatible instances are ever present. The event init path allows multiple events but hardware enable/disable is PMU-wide. AXI filter validation limits each channel to four selected ports. Interrupt handling treats all IRQ invocations as handled even if the backend reports no DDR PMU interrupt.

## Test/Build Signals
Build signals require the composite Amlogic object linking core and backend. Runtime signals include event source registration as `meson_ddr_bw`, visible channel event aliases matching hardware channel count, IRQ accumulation over time, perf stat counts in MB-scaled events, and context migration when the selected CPU is offlined.
