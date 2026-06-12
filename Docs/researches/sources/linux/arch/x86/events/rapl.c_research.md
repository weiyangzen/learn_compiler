# Research: sources/linux/arch/x86/events/rapl.c

## Purpose
This file implements the x86 RAPL PMU driver that exposes Intel and AMD/Hygon energy counters to perf as read-only, system-wide energy events.

## Important APIs/Data Structures
- `struct rapl_pmu` tracks per-scope runtime state: active events, CPU binding, lock, and hrtimer.
- `struct rapl_pmus` wraps a `struct pmu`, counter mask, and an array of `rapl_pmu` instances for package, die, or core scope.
- `struct rapl_model` selects per-family MSR tables, supported-event masks, power-unit MSR, and unit quirks.
- `rapl_pmu_event_init/add/start/stop/read/del` implement the perf PMU callbacks.
- Static `perf_msr` tables map logical domains such as package, DRAM, GPU, psys, and AMD core to MSRs and sysfs groups.

## Control Flow
- Module init matches the CPU against `rapl_model_match`, reads hardware power units, allocates scoped PMUs, probes available MSRs, and registers `power` and optionally `power_core` PMUs.
- Event init validates type, forbids sampling, masks config to the domain selector, chooses the correct MSR by PMU scope, checks the probed counter mask, and binds the event to a scoped `rapl_pmu`.
- Active events are polled by a per-scope hrtimer. The timer walks the active list, reads free-running 32-bit energy counters, handles wraparound, scales them to a fixed 32.32 joule unit, and accumulates into `event->count`.
- Stop paths remove events from the active list, cancel the timer when the last event leaves, and optionally force a final counter update.

## Dependencies
- Uses perf core PMU registration and event sysfs support from `<linux/perf_event.h>`.
- Depends on x86 topology helpers, MSR access, `perf_msr_probe()`, and CPU family matching.
- Uses hrtimers instead of PMIs because RAPL counters are exposed as free-running read-only energy meters.

## Integration Points
- Registers the `power` PMU name used by userspace perf tooling.
- Exposes event descriptions, units, and scales in sysfs under `events/` and `format/`.
- Relies on topology package/die/core mappings to instantiate one PMU object per hardware scope.

## Risks
- Scope handling is subtle: Intel package counters are treated as die-scope on most platforms, while AMD/Hygon are package-scope.
- Unit quirks for HSW DRAM and SPR psys must stay aligned with vendor behavior or reported joules will be wrong.
- The driver assumes polling frequency derived from power-unit width is enough to avoid 32-bit counter overflow; mis-sizing that interval can undercount.

## Test/Build Signals
- Built as a module with `module_init()`/`module_exit()`.
- Good runtime signals include successful PMU registration (`power`, `power_core`), sane sysfs event groups for only supported domains, and monotonically increasing energy counts with the documented fixed scale.
- The `perf_msr_probe()` path is especially important on partially implemented or virtualized RAPL environments.
