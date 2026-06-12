# Research: sources/linux/drivers/perf/arm_pmuv3.c

## Purpose
This file implements the ARMv8/ARMv9 architectural PMUv3 CPU PMU driver. It maps perf events to PMUv3 event numbers, exposes PMUv3 sysfs event/format/capability attributes, programs system-register counters and filters, handles overflow interrupts, supports long and chained counters, handles optional user-space counter reads, integrates branch-record buffer extension support, and probes/registers PMUv3 PMUs through device tree or ACPI.

## Important APIs/Data Structures
The driver initializes `struct arm_pmu` callbacks through `armv8_pmu_init`. Key callbacks include `armv8pmu_handle_irq`, `armv8pmu_enable_event`, `armv8pmu_disable_event`, `armv8pmu_read_counter`, `armv8pmu_write_counter`, `armv8pmu_get_event_idx`, `armv8pmu_clear_event_idx`, `armv8pmu_set_event_filter`, `armv8pmu_reset`, `armv8pmu_start`, and `armv8pmu_stop`.

Important data includes architectural and implementer event maps, PMCEID bitmaps in `struct arm_pmu`, `reg_pmmir` for capability sysfs files, `pmuver`, counter masks including `ARMV8_PMU_CYCLE_IDX` and optional `ARMV8_PMU_INSTR_IDX`, and per-CPU branch-stack buffers allocated when BRBE is present. The format ABI exposes `event`, `long`, `rdpmc`, `threshold`, `threshold_compare`, and `threshold_count`.

## Control Flow
Probe starts from either the OF platform driver or `arm_pmu_acpi_probe`. `armv8_pmu_init` calls `armv8pmu_probe_pmu`, which runs on one supported CPU to verify PMUv3 presence, read PMU version, discover general counters from PMCR, add dedicated cycle and optional instruction counters, read PMCEID and extended PMCEID support bitmaps, read PMMIR for PMUv3p4 capabilities, and probe BRBE. It then installs callbacks, sysfs groups, optional scheduling callbacks for branch records, and the `kernel/perf_user_access` sysctl.

Event mapping first translates generic perf hardware/cache/raw events through PMUv3 maps, prefers architected `BR_RETIRED` or `PC_WRITE_RETIRED` for branch instructions, rejects standalone CHAIN events, records 64-bit requests, validates user-read requests, and exposes only architected events present in PMCEID unless an implementation-specific fallback map accepts them. Event filters encode EL0/EL1/EL2 exclusion, host/guest behavior under VHE or hyp mode, threshold controls, and branch-record validation.

Counter allocation prefers the dedicated cycle counter for CPU cycles when thresholding, branch stacks, and SMT rules permit. It prefers the dedicated instruction counter for instruction-retired events when present and not user-readable. Other events use general counters; 64-bit events on PMUs without long-counter support can allocate a chained even/odd pair unless user-space reads require a single counter. Start programs user-access state, KVM PMU state, optional BRBE, then enables PMCR. Overflow handling clears PMOVS flags, stops the PMU, updates/reloads each overflowed event, optionally reads branch records, signals perf overflow, and restarts.

`arch_perf_update_userpage` fills perf mmap page time conversion fields using sched-clock data when it is based on the arch timer and advertises direct counter reads when `rdpmc` was accepted.

## Dependencies
The file depends on ARM PMUv3 system-register accessors, `linux/perf/arm_pmu.h`, `linux/perf/arm_pmuv3.h`, PMCEID/PMMIR/PMCR architectural definitions, KVM PMU host/guest coordination, BRBE helpers from `arm_brbe.h`, ACPI and OF platform discovery, arch timer/sched-clock data for user pages, sysctl registration, and lockup detector retry after successful driver init.

## Integration Points
The common ARM PMU core supplies generic perf callbacks and registration. Device-tree compatible strings map many ARM, Neoverse, NVIDIA, Samsung, Cavium, and Broadcom PMUs to init functions, with extra cache-event maps for selected cores. On ACPI systems this driver uses `arm_pmu_acpi_probe`. KVM hooks synchronize counter enable/disable and PMUSERENR handling. Perf user-space consumes `events`, `format`, `caps`, and the optional mmap user-read ABI.

## Risks
Counter allocation has several architectural constraints: chained 64-bit counters need adjacent even/odd general counters, user-readable events cannot be chained, PMCCNTR is avoided for thresholding, branch stack events, and SMT cycle semantics. Event visibility depends on PMCEID bitmaps and extra maps; incorrect PMCEID handling can expose unsupported events or hide valid ones. User counter access must avoid leaking unused counter values on pre-PMUv3p9 systems and must coordinate with KVM guest PMUSERENR state. Threshold fields are writable only when PMMIR reports support and are disabled on AArch32. Overflow handling stops the whole PMU, so restart ordering matters for grouped events and BRBE state.

## Test/Build Signals
Build coverage requires ARMv8 PMUv3 perf support and either OF or ACPI probing. Runtime tests should cover PMU registration on representative compatible strings, PMCEID-gated sysfs event visibility, raw/common/cache event mapping, CPU cycle and instruction dedicated-counter allocation, 64-bit long-counter and chained-counter allocation, rejected standalone CHAIN events, threshold validation, exclusion filters, branch-stack events with and without BRBE, `perf_user_access` sysctl transitions, user mmap read fields, KVM guest/host counter deferral, CPU hotplug reset, and overflow sampling.
