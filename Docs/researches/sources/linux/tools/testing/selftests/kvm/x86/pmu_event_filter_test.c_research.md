# Research: sources/linux/tools/testing/selftests/kvm/x86/pmu_event_filter_test.c

## Purpose
This selftest validates x86 `KVM_SET_PMU_EVENT_FILTER`, including allow and deny lists, masked-event filtering, disabled vPMU configuration, ioctl validation, and Intel fixed-counter filtering. It is aimed at catching regressions in KVM's virtual PMU event admission policy.

## Important APIs/Data Structures
The central structure is a local mirror of `struct kvm_pmu_event_filter`, named `struct __kvm_pmu_event_filter`, with action, event count, fixed-counter bitmap, flags, and event array. Guest/host communication uses `GUEST_SYNC`, `sync_global_to_guest()`, and `sync_global_from_guest()` around `pmc_results`. The file relies heavily on PMU MSRs such as `MSR_P6_EVNTSEL*`, `MSR_IA32_PMC*`, AMD K7 PMU aliases, `MSR_CORE_PERF_GLOBAL_CTRL`, and fixed-counter MSRs.

## Control Flow
`main()` gates on PMU and event-filter capabilities, chooses Intel or AMD guest code, performs a guest PMU sanity check, then runs filter behavior tests. Guest code programs branch/instruction counters in a loop and syncs measured results back to userspace. Additional guest code covers masked load/store events and fixed counters. Host test helpers set filters, run vCPUs to sync points, and assert whether counters increment.

## Dependencies
The file depends on KVM selftest helpers from `kvm_util.h`, `processor.h`, `pmu.h`, and `test_util.h`. Hardware dependencies include Intel architectural PMU support, AMD Zen PMU encodings, `KVM_CAP_PMU_EVENT_FILTER`, and `KVM_CAP_PMU_EVENT_MASKED_EVENTS`.

## Integration Points
It integrates with KVM through `KVM_SET_PMU_EVENT_FILTER`, `KVM_CAP_PMU_CAPABILITY`, guest MSR emulation, and vCPU CPUID-derived PMU properties. It also exercises selftest PMU errata handling via `this_pmu_has_errata()`.

## Risks
The masked-event section is CPU-model sensitive and only runs for known Intel server models or AMD PMUs. PMU counter overcount errata and nested environments can make naive counts unreliable, so the test intentionally checks zero/nonzero behavior in many places.

## Test/Build Signals
A passing run exits zero after all KVM assertions succeed. Skip signals come from missing PMU, filter, masked-event, or CPU feature capabilities. Failures appear as assertion mismatches on counter values, ioctl return codes, fixed-counter bitmap behavior, or guest PMU sanity checks.
