# Research: sources/linux/arch/x86/events/msr.c

## Purpose
This file implements the x86 `msr` perf PMU, a lightweight PMU that exposes a small set of machine-specific register counters or state reads as perf events. It covers timestamp counter access plus optional APERF/MPERF/PPERF, SMI count, PTSC, IRPERF, and thermal-status derived readings, and registers them under a standalone PMU named `msr`.

## Important APIs And Data Structures
- `enum perf_msr_id` defines the stable perf event IDs used in `attr.config` and in the `msr[]` descriptor table.
- `struct perf_msr msr[]` is the central capability table. Each row binds one logical event ID to an MSR number, an optional sysfs attribute group, and a probe predicate such as `test_aperfmperf()` or `test_intel()`.
- Sysfs event exposure is built with `PMU_EVENT_ATTR_STRING(...)`, `PMU_EVENT_GROUP(...)`, and `struct attribute_group` instances such as `events_attr_group`, `group_therm`, and `format_attr_group`.
- `static unsigned long msr_mask` is the runtime availability bitmap returned by `perf_msr_probe()`, used to reject events whose MSRs or feature gates are absent.
- `static struct pmu pmu_msr` plugs this file into the generic perf core with the expected callbacks for init, add/delete, start/stop, and read.

## Control Flow
- `msr_init()` runs at `device_initcall` time. If the boot CPU lacks `X86_FEATURE_TSC`, the driver declines registration. Otherwise it calls `perf_msr_probe(msr, PERF_MSR_EVENT_MAX, true, NULL)` to detect which logical MSR events are actually safe and available, stores the resulting bitmask in `msr_mask`, and registers `pmu_msr` as the `msr` PMU.
- User-space event creation enters `msr_event_init()`:
  - it verifies the requested `perf_event` targets this PMU,
  - rejects sampling and unsupported config IDs,
  - uses `array_index_nospec()` to harden the table index,
  - checks `msr_mask` to ensure the probed feature exists,
  - then records the selected MSR number in `event->hw.event_base` and the logical event ID in `event->hw.config`.
- Counter access is intentionally simple:
  - `msr_read_counter()` reads the configured MSR with `rdmsrq()` when `event_base` is nonzero, or falls back to `rdtsc_ordered()` for the TSC pseudo-event.
  - `msr_event_start()` snapshots the current value into `event->hw.prev_count`.
  - `msr_event_update()` uses a `local64_try_cmpxchg()` loop to atomically refresh `prev_count` against concurrent NMI reads, then folds the delta or sampled state into `event->count`.
  - `msr_event_stop()` and `msr_event_del()` force a final update, while `msr_event_add()` optionally starts immediately when `PERF_EF_START` is set.
- Event-specific counting rules are embedded in `msr_event_update()`:
  - `MSR_SMI_COUNT` deltas are sign-extended from 32 bits.
  - `MSR_IA32_THERM_STATUS` is treated as a sampled state, not an accumulating counter; when the valid bit is set, bits 16..21 become the exposed thermal margin, otherwise the count is set to `-1`.
  - All other MSR-backed events accumulate a simple `now - prev` delta.

## Dependencies
- Kernel headers: `<linux/perf_event.h>` for perf core structures and PMU registration, `<linux/sysfs.h>` for attribute groups, and `<linux/nospec.h>` for `array_index_nospec()`.
- Architecture support: `<asm/msr.h>` for `rdmsrq()` and MSR constants, plus feature predicates like `boot_cpu_has(...)` and `boot_cpu_data`.
- Local integration: `"probe.h"` provides `struct perf_msr` and `perf_msr_probe()`, which centralize feature/MSR availability probing for this class of PMU.

## Integration Points
- Registers a PMU named `msr`, so perf tooling can open events such as `msr/tsc/`, `msr/aperf/`, or raw `msr/event=0xNN/` selections depending on what the probe path exposed.
- Publishes event descriptions and format metadata through sysfs `events/` and `format/` groups. `attr_update` lets only the supported optional event groups appear after probing.
- Depends on perf core lifecycle callbacks rather than interrupt-driven overflow handling; the PMU advertises `PERF_PMU_CAP_NO_INTERRUPT | PERF_PMU_CAP_NO_EXCLUDE`, making it a polled/counting-only PMU with no exclusion filtering support.

## Risks
- The PMU mixes true monotonically increasing counters with sampled state-like values such as thermal margin. Callers expecting uniform counter semantics can misread `cpu_thermal_margin`.
- Availability depends on both CPU feature bits and successful probing of specific MSRs. If either side is wrong, events may appear absent or, worse, read undefined registers.
- `msr_event_update()` assumes specific register widths and semantics for special cases like `MSR_SMI_COUNT`; hardware behavior changes would require targeted handling here.
- This PMU provides no sampling mode and no interrupt support, so users relying on generic perf expectations may get `-EINVAL` or unexpectedly limited behavior.

## Test/Build Signals
- Build signal: successful compilation confirms the local `perf_msr` probe interface, PMU macros, and x86 MSR constants still match this implementation.
- Boot/runtime signal: when loaded on a TSC-capable x86 system, the kernel should register a `msr` PMU and populate `events/` with at least `tsc`, plus any optional groups allowed by `perf_msr_probe()`.
- Functional validation would use `perf stat -e msr/...` to confirm:
  - `tsc` increments continuously,
  - APERF/MPERF/PTSC/IRPERF only appear on supported CPUs,
  - `cpu_thermal_margin` returns a current reading rather than an accumulating total,
  - unsupported config IDs and sampling requests are rejected cleanly.
- No dedicated tests live in this file; the practical verification path is kernel build success plus on-machine perf smoke tests against the exported `msr` PMU.
