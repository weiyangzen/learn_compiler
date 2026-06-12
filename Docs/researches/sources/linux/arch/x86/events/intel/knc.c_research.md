# Research: sources/linux/arch/x86/events/intel/knc.c

## Purpose
This file provides the Intel Xeon Phi Knights Corner PMU backend for perf. It defines architectural event mappings, cache-event translations, counter constraints, interrupt handling, and a `struct x86_pmu` descriptor specialized for the KNC performance-monitoring hardware.

## Important APIs/Data Structures
- `knc_perfmon_event_map[]`: maps generic perf hardware events such as cycles, instructions, and branch misses to KNC raw encodings.
- `knc_hw_cache_event_ids[][][]`: translates generic cache-event triples into Knights Corner raw events.
- `knc_event_constraints[]`: limits specific events to specific counters using `INTEL_EVENT_CONSTRAINT`.
- PMU control helpers:
  - `knc_pmu_disable_all()`
  - `knc_pmu_enable_all()`
  - `knc_pmu_disable_event()`
  - `knc_pmu_enable_event()`
  - `knc_pmu_get_status()`
  - `knc_pmu_ack_status()`
- `knc_pmu_handle_irq()`: PMI handler for overflow processing.
- `static const struct x86_pmu knc_pmu`: the PMU descriptor installed into global `x86_pmu`.

## Control Flow
1. `knc_pmu_init()` installs `knc_pmu` into the global `x86_pmu` and copies the KNC cache-event mapping into `hw_cache_event_ids`.
2. Generic x86 perf code uses the descriptor callbacks for event configuration and scheduling:
  - `x86_pmu_hw_config` builds normal event selector state.
  - `x86_schedule_events` handles assignment.
3. PMU start/stop paths use `knc_pmu_enable_all()` / `disable_all()` to toggle the two global counter-enable bits in `MSR_KNC_IA32_PERF_GLOBAL_CTRL`.
4. Per-event enable/disable simply sets or clears `ARCH_PERFMON_EVENTSEL_ENABLE` in the event’s selector MSR.
5. On a PMI, `knc_pmu_handle_irq()` disables all counters, reads global overflow status, acknowledges it, iterates overflow bits, and for each active event:
  - restarts the event with `intel_pmu_save_and_restart()`
  - prepares `perf_sample_data`
  - calls `perf_event_overflow()`
6. The handler loops until no further status bits remain, with a hard stop after 100 iterations to detect a stuck interrupt condition, then re-enables counters if the PMU is still logically enabled.

## Dependencies
- Core x86 perf code in `../perf_event.h`, especially `cpu_hw_events`, `x86_pmu_hw_config`, `x86_schedule_events`, and `intel_pmu_save_and_restart`.
- MSR helpers from `<asm/msr.h>`.
- APIC interrupt accounting via `<asm/hardirq.h>` and `apic_perf_irqs`.
- Generic perf data structures and overflow delivery from `<linux/perf_event.h>`.

## Integration Points
- Exposes KNC-specific PMU format attributes `event`, `umask`, `edge`, `inv`, and `cmask` to perf sysfs through `intel_knc_formats_attr`.
- Hooks into the common x86 perf interrupt path via `knc_pmu.handle_irq`.
- Reuses generic scheduling/config code for everything except KNC-specific control MSRs and status handling.
- Populates `hw_cache_event_ids`, allowing generic cache event requests to work on Knights Corner.

## Risks
- The PMU descriptor advertises only two counters via `cntr_mask64 = 0x3`, so multiplexing pressure is high and unsupported concurrent event sets can fail or over-multiplex.
- Knights Corner uses version `0` style PMU semantics with custom global control/status MSRs; regressions in common x86 perf code may be more likely if assumptions drift toward newer architectural PMUs.
- The IRQ handler trusts `cpuc->events[bit]` for every overflow bit. If event state and status bits become inconsistent, overflow handling could misattribute or skip samples.
- The loop guard at 100 iterations shows the hardware or control flow can get stuck asserting PMIs; this path falls back to warnings and debug printing rather than stronger recovery.

## Test/Build Signals
- Build signals:
  - Static PMU descriptor `knc_pmu` fully describes the backend and is copied into `x86_pmu` at init.
  - Cache and generic event tables are compile-time constants, making mapping coverage explicit.
- Runtime signals:
  - Successful init is implied by `knc_pmu_init()` returning 0 and the generic x86 perf layer using the installed descriptor.
  - PMI activity increments `apic_perf_irqs`.
  - A stuck interrupt loop emits `perf: irq loop stuck!` and `perf_event_print_debug()`.
  - Correct behavior is observable via successful creation of generic and cache events and delivery of overflows through the perf sampling path.
