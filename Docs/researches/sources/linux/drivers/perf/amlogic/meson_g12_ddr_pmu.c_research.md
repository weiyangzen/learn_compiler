# Research: sources/linux/drivers/perf/amlogic/meson_g12_ddr_pmu.c

## Purpose
This file provides the G12A/G12B/SM1 hardware backend for the Amlogic DDR PMU core. It defines register offsets, AXI port format attributes, DDR clock calculation, counter enable/disable, AXI filter programming, counter reads, interrupt acknowledgement, compatible data, and platform driver registration.

## Important APIs/Data Structures
- `g12_pmu_format_attrs[]` describes user-visible AXI filter bits for `config1`.
- `dmc_g12_get_freq_quick()` derives DDR timer programming from the PLL register.
- `dmc_g12_counter_enable()` programs a 100 ms timer and enables all four channels.
- `dmc_g12_config_fiter()` and `dmc_g12_set_axi_filter()` program per-channel port/subport masks.
- `dmc_g12_get_counters()` reads total and per-channel grant/request counters.
- `dmc_g12_irq_handler()` detects `DMC_QOS_IRQ`, snapshots counters, and clears the IRQ.
- `g12a_dmc_info`, `g12b_dmc_info`, and `sm1_dmc_info` provide hardware capabilities.

## Control Flow
The platform driver matches one of three device tree compatibles and passes backend data to the shared core through `of_device_get_match_data()`. When perf starts monitoring, the core calls this backend to set filters and enable counters. The timer causes an interrupt after the programmed interval; the backend reads and acknowledges it, then the core accumulates counts and reenables the timer if needed. Removal delegates to the core cleanup.

## Dependencies
The backend depends on platform device tree matching, MMIO accessors, perf format attribute macros, and the shared Amlogic DDR PMU header. It is linked with `meson_ddr_pmu_core.c` in the same composite object.

## Integration Points
Compatible strings are `amlogic,g12a-ddr-pmu`, `amlogic,g12b-ddr-pmu`, and `amlogic,sm1-ddr-pmu`. The `struct dmc_hw_info` callbacks are consumed by the core without the core knowing register layout details.

## Risks
The function name `dmc_g12_config_fiter` is misspelled but local. `dmc_g12_set_axi_filter()` checks `channel > chann_nr`, which permits `channel == chann_nr`; callers currently derive valid channel indexes, but the boundary is worth noting. PLL-derived timer programming assumes expected register layout and a nonzero divider. Capability masks must match the format attribute list or sysfs visibility can be wrong.

## Test/Build Signals
Build signals include successful composite linkage and device tree match table export. Runtime signals include correct PMU registration for each compatible, visible AXI format attributes according to capability masks, periodic IRQs, nonzero total/channel counters, and cleared filter/counter registers after stop.
