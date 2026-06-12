# Research: sources/linux/arch/x86/events/core.c

## Purpose
This is the central x86 perf PMU core. It owns global PMU discovery and registration, hardware reservation, event validation, counter scheduling, event lifecycle management, transaction handling, user `rdpmc` exposure, interrupt handling entry points, and architecture-specific helpers such as callchain collection and userpage capability export.

## Important APIs/Data Structures
- Global state: `struct x86_pmu x86_pmu`, the top-level hardware capability and callback table; `static struct pmu pmu`, the perf-visible CPU PMU; and per-CPU `struct cpu_hw_events cpu_hw_events`.
- Static calls such as `x86_pmu_add`, `x86_pmu_del`, `x86_pmu_read`, `x86_pmu_schedule_events`, and `x86_pmu_handle_irq`: these decouple generic flow from vendor-specific implementations.
- Reservation/exclusivity helpers: `x86_reserve_hardware()`, `x86_release_hardware()`, `x86_add_exclusive()`, and `x86_del_exclusive()`.
- Event setup path: `x86_setup_perfctr()`, `x86_pmu_hw_config()`, `__x86_pmu_event_init()`, and `x86_pmu_event_init()`.
- Scheduling path: `collect_events()`, `perf_assign_events()`, `x86_schedule_events()`, and `x86_assign_hw_event()`.
- Runtime lifecycle: `x86_pmu_add()`, `x86_pmu_start()`, `x86_pmu_stop()`, `x86_pmu_del()`, `x86_pmu_enable()`, and `x86_pmu_disable()`.
- Transaction helpers: `x86_pmu_start_txn()`, `x86_pmu_cancel_txn()`, and `x86_pmu_commit_txn()`.
- Registration/init path: `init_hw_perf_events()`.

## Control Flow
Boot-time setup starts in `init_hw_perf_events()`. It selects a vendor PMU initializer (`intel_pmu_init()`, `amd_pmu_init()`, or `zhaoxin_pmu_init()`), checks APIC and PMU hardware availability, applies PMU quirks, fills default callbacks for read/update/set-period paths, updates static calls, installs CPU hotplug states, and registers either the single `cpu` PMU or multiple hybrid PMUs.

Event creation flows through `x86_pmu_event_init()`. The function filters accepted perf event types, validates hybrid CPU affinity when needed, calls `__x86_pmu_event_init()` to reserve hardware and initialize `hw_perf_event` fields, then validates either the single event or the full event group using fake per-CPU scheduling state. Successful events may be marked user-readable through `rdpmc`.

Hardware configuration is assembled in layers:
- `x86_pmu_hw_config()` handles precise-IP policy, branch-stack implications, sampling-period bounds, register sampling constraints, and generic enable bits.
- `x86_setup_perfctr()` resolves raw, hardware, or cache events into concrete event select values and extra registers.
- vendor hooks can extend or override details via the `x86_pmu` callback table.

Scheduling and activation are separated. `x86_pmu_add()` collects the event into `cpu_hw_events`, runs schedulability checks unless inside a transaction, commits the event list bookkeeping, then invokes any vendor-specific add hook. Later `x86_pmu_enable()` applies or reuses counter assignments, reprograms moved events, starts new or restarted counters, updates LAPIC state, and finally calls the vendor/global enable-all hook.

Count maintenance uses `x86_perf_event_update()` for generic delta extraction and `x86_perf_event_set_period()` for sampling counter reloads. Stop/del paths call `x86_pmu_stop()` and `x86_pmu_del()` to disable counters, flush residual deltas, release constraints, compact event arrays, and invoke vendor-specific teardown hooks. Group scheduling transactions temporarily disable the PMU, batch event additions, and either commit assignments or truncate the speculative additions on cancel.

Beyond event scheduling, this file also provides:
- `rdpmc` sysfs controls and mmap bookkeeping for user-space counter reads;
- PMU capability export helpers for KVM and userspace;
- callchain and instruction-pointer helpers for x86 user/kernel stacks;
- architecture-specific misc flag derivation for perf records.

## Dependencies
- Core Linux perf infrastructure, CPU hotplug, NMI registration, APIC/LAPIC support, CR4 management, unwind helpers, uprobe integration, KVM-facing exports, and hybrid CPU support.
- Vendor-specific PMU initializers and callback implementations plugged into `x86_pmu`.
- MSR/RDPMC accessors and large collections of x86 perf constants from architecture headers.
- Extra subsystems such as DS/BTS/LBR reservation, PEBS handling, and userpage timing conversion.

## Integration Points
- This file is the integration hub for x86 perf: vendor PMU files populate `x86_pmu`, while the generic perf core calls the exported `struct pmu pmu` callbacks defined here.
- It coordinates with LBR/BTS/DS support through reservation and exclusivity accounting.
- Hybrid PMU registration, CPU hotplug state installation, and KVM-exported helpers all originate here.
- User-visible sysfs attributes (`rdpmc`, `caps/max_precise`, event and format groups) are assembled here for the CPU PMU.

## Risks
- The file is concurrency-heavy: NMI updates, CPU hotplug, task scheduling, and transaction batching all interact through shared per-CPU state.
- Correctness depends on static-call tables being fully initialized; missing callbacks would fail late and sometimes silently if defaults are incomplete.
- Scheduling logic must balance hardware constraints, paired counters, metric events, and SMT exclusivity; small regressions can cause hard-to-debug `-EINVAL` scheduling failures.
- Hardware reservation and exclusivity bugs can leak PMU ownership across features such as BTS, PT, and LBR.
- The file mixes lifecycle management with arch-specific helpers, so seemingly unrelated edits can affect PMU availability, user `rdpmc`, or sample record semantics.

## Test/Build Signals
- Build success is a strong signal because this file touches most x86 perf interfaces: hotplug callbacks, static calls, PMU registration, callchain unwinding, and KVM exports.
- Runtime signals include successful boot-time PMU detection, registration of `cpu` or hybrid PMUs, functional event validation and scheduling, correct `rdpmc` sysfs behavior, and working NMI-driven sampling.
- Failure paths are explicit and informative: unsupported vendors fall back to software events only, broken PMU hardware is disabled after MSR checks, and invalid groups are rejected during fake scheduling validation.
