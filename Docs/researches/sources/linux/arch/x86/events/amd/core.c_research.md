# Research: sources/linux/arch/x86/events/amd/core.c

## Purpose
Implements the main AMD core PMU backend for x86 perf. It provides event maps, hardware configuration, counter constraints, interrupt handling, branch-stack integration, family-specific quirks, virtualization masking, and CPU hotplug setup for AMD performance counters.

## Important APIs/Data Structures
Important routines include `amd_pmu_init`, `amd_core_pmu_init`, `amd_pmu_hw_config`, `amd_pmu_handle_irq`, `amd_pmu_v2_handle_irq`, `amd_get_event_constraints*`, and `amd_pmu_enable_virt/disable_virt`. Major data structures are the static `amd_pmu` `struct x86_pmu`, family-specific hardware and cache-event maps, `pair_constraint`, family-specific `event_constraint` objects, and per-CPU `cpu_hw_events` fields such as `amd_nb`, `lbr_sel`, and `perf_ctr_virt_mask`.

## Control Flow
Initialization seeds `x86_pmu` with the AMD backend, then upgrades behavior for core-performance-counter extensions, PerfMon v2, Fam15h/Fam17h+/Fam19h constraint rules, and branch-stack support via LBR or BRS. Event setup flows through `amd_pmu_hw_config`, which forwards precise events to IBS when possible, applies raw event bits, host/guest exclusion policy, pair-event tagging, and branch-stack-specific configuration. Runtime counting is driven either by classic per-counter enable/disable and `amd_pmu_handle_irq` or by PerfMon v2 global-status handling in `amd_pmu_v2_handle_irq`, which freezes counters, snapshots branch state, updates periods, emits perf samples, and acknowledges overflow bits.

## Dependencies
Depends on the generic x86 perf core in `../perf_event.h`, MSR/APIC helpers, static-call hooks, optional branch-stack backends from `amd/lbr.c` or `amd/brs.c`, IBS support via `get_ibs_caps/forward_event_to_ibs`, and topology data for northbridge/shared-counter constraints.

## Integration Points
This is the central AMD PMU backend consumed by the generic x86 perf framework. It integrates branch sampling, IBS forwarding, CPU hotplug, virtualization support for KVM, sysfs format/event groups, and family-specific counter-allocation constraints.

## Risks
This file has many architecture- and family-specific branches, so regressions are easy when adding new PMU versions or event constraints. Interrupt handling is particularly delicate because AMD PMIs can be delayed by NMI latency, prompting special overflow waiting and claim-window logic. Shared northbridge counters, pair counters, and virtualization masks all add coordination complexity.

## Test/Build Signals
Build signals are successful registration of the AMD PMU, family-specific compile-time data, and optional branch-stack integrations. Runtime signals are correct `perf stat/record` behavior across AMD families, sane sysfs format and event exposure, reliable overflow handling without spurious NMI warnings, and proper host/guest counting behavior under KVM.
