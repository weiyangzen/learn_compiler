# Research: sources/linux/arch/x86/events/intel/cstate.c

## Purpose
This file exposes Intel C-state residency MSRs as perf PMUs. It turns read-only free-running counters into perf events so users can collect package, core, and module idle residency alongside other perf data without direct MSR tooling. The implementation is intentionally counting-only: no sampling, no task context, and no exclude filters.

## Important APIs/Data Structures
- `struct cstate_model`: per-CPU-family description of supported core/package/module residency events and quirk flags.
- `struct perf_msr core_msr[]`, `pkg_msr[]`, `module_msr[]`: tables that map perf event ids to concrete MSRs and sysfs event groups.
- `struct pmu cstate_core_pmu`, `cstate_pkg_pmu`, `cstate_module_pmu`: three PMU registrations with scopes `CORE`, `PKG`/`DIE`, and `CLUSTER`.
- `cstate_pmu_event_init()`: validates event type/config and binds the selected event to the proper MSR.
- `cstate_pmu_event_update()`: performs the core accumulation logic by reading the current MSR value and folding the delta into `event->count`.
- `perf_msr_probe()`: external helper used to probe which MSRs really exist on the running CPU and to populate event visibility masks.
- `intel_cstates_match[]`: CPU model match table that selects one `cstate_model`.

## Control Flow
1. Module init enters `cstate_pmu_init()`.
2. The code rejects virtualized environments with `X86_FEATURE_HYPERVISOR`.
3. `x86_match_cpu()` selects a `cstate_model` for the boot CPU.
4. `cstate_probe()` applies model quirks, probes the MSR tables with `perf_msr_probe()`, and sets `has_cstate_*` flags.
5. `cstate_init()` registers up to three PMUs. Package scope is renamed to `cstate_die` and re-scoped to `PERF_PMU_SCOPE_DIE` when the topology reports multiple dies per package.
6. When users create events, `cstate_pmu_event_init()` enforces system-wide usage (`event->cpu >= 0`), rejects sampling, bounds-checks the event id, and assigns `event->hw.event_base`.
7. `add` optionally calls `start`; `start` snapshots the current MSR into `prev_count`; `read`/`stop` call `cstate_pmu_event_update()` to accumulate deltas.
8. Module exit unregisters any PMUs that were successfully registered.

## Dependencies
- Linux perf core APIs from `<linux/perf_event.h>` and the x86 perf support layer in `../perf_event.h`.
- MSR access helpers from `<asm/msr.h>`.
- CPU-family matching from `<asm/cpu_device_id.h>` and `<asm/intel-family.h>`.
- `perf_msr_probe()` from `../probe.h` to validate event availability and populate sysfs event groups safely.
- Topology information via `topology_max_dies_per_package()`.

## Integration Points
- Registers perf PMUs named `cstate_core`, `cstate_pkg`, `cstate_module`, or `cstate_die`.
- Exposes perf sysfs `events/` and `format/` groups so userspace can discover event encodings like `event=0x00`.
- Relies on the generic perf event lifecycle (`event_init`, `add`, `start`, `stop`, `read`, `del`) but uses `perf_invalid_context` to avoid task scheduling semantics.
- Shares the same underlying residency MSRs with other kernel or userspace tools such as turbostat; the code is designed around concurrent read-only access.

## Risks
- The file contains model-specific quirk rewrites for MSR addresses. Incorrect quirk handling would silently attribute counts to the wrong residency source.
- `cstate_probe()` writes the KNL core C6 quirk into `pkg_msr[PERF_CSTATE_CORE_C6_RES].msr`; this is a cross-table index usage and is an obvious maintenance hazard because it depends on enum alignment rather than table naming.
- Counters are free-running MSRs, so values can advance while perf is not actively managing them; the code assumes unsigned delta arithmetic is sufficient for long-running accumulation.
- No sampling or exclude modes are supported. Callers expecting per-task attribution, interrupt-driven collection, or kernel/user filtering will get `-EINVAL`.
- The PMU surface varies heavily by CPU model and by whether `perf_msr_probe()` confirms actual MSR presence, so portability assumptions in userspace can fail.

## Test/Build Signals
- Build signals:
  - `MODULE_DEVICE_TABLE(x86cpu, intel_cstates_match)` ties the code to CPU-model autoload behavior.
  - `BUILD_BUG_ON(sizeof(_format) >= PAGE_SIZE)` guards generated format strings.
  - Static PMU descriptors and attribute groups indicate this file is compiled as a self-contained PMU driver.
- Runtime signals:
  - Successful registration produces PMUs discoverable through perf sysfs.
  - Registration failures log `Failed to register cstate ... pmu`.
  - Unsupported environments return `-ENODEV` early for hypervisors, unmatched CPUs, or fully absent MSRs.
  - Functional validation is primarily by successful `perf stat -a` style event creation and monotonically increasing residency counts.
