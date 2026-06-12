# Research: sources/linux/include/clocksource/hyperv_timer.h

## Purpose
Defines the Hyper-V guest timer and reference-TSC page interface used by Linux guests running under the Microsoft hypervisor.

## Important APIs/Data Structures
Important macros/constants include `__CLKSOURCE_HYPERV_TIMER_H`, `HV_MAX_MAX_DELTA_TICKS`, `HV_MIN_DELTA_TICKS`. Important callable APIs include `hv_stimer_alloc`, `hv_stimer_cleanup`, `hv_stimer_legacy_init`, `hv_stimer_legacy_cleanup`, `hv_stimer_global_cleanup`, `hv_stimer0_isr`, `hv_init_clocksource`, `hv_remap_tsc_clocksource`, `hv_get_tsc_pfn`, `hv_get_tsc_page`, `hv_adj_sched_clock_offset`.

## Control Flow
When `CONFIG_HYPERV_TIMER` is enabled the header declares stimer lifecycle functions and implements `hv_read_tsc_page_tsc()`, which repeatedly samples the hypervisor TSC page sequence, scale, offset, and raw timer until a stable sequence is observed. Disabled builds receive safe stubs returning no clocksource.

## Dependencies
Direct includes are `linux/clocksource.h`, `linux/math64.h`, `hyperv/hvhdk.h`, `asm/hyperv_timer.h`. Configuration-sensitive paths mention `CONFIG_HYPERV_TIMER`.

## Integration Points
Used by VMbus, clocksource, sched-clock, and Hyper-V initialization code.

## Risks
The TSC-page read protocol relies on memory barriers and sequence validation; weakening it can return inconsistent time. Stimer cleanup and legacy interrupt paths are CPU-lifecycle sensitive.

## Test/Build Signals
Guest boot under Hyper-V, clocksource selection logs, suspend/resume and CPU hotplug tests, and disabled-config builds are key signals.
