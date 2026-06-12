# Research: sources/linux/arch/x86/events/amd/uncore.c

## Purpose
This file implements AMD uncore perf PMUs for Data Fabric/Northbridge, L3 or legacy L2, and PerfMonV2 UMC memory-controller counters. It discovers topology-dependent PMU instances, manages per-context counter ownership, exposes PMU-specific sysfs formats, and maintains software polling for uncore counters that do not generate overflow interrupts.

## Important APIs/Data Structures
- `struct amd_uncore_ctx`: per-active-context state containing event slots, active bitmaps, active event count, and a pinned hrtimer used to poll counters.
- `struct amd_uncore_pmu`: one exported PMU instance, including name, counter count, MSR base, RDPMC base, group id, CPU affinity mask, registered `struct pmu`, and per-CPU context pointers.
- `union amd_uncore_info`: compact per-CPU discovery record carrying auxiliary topology data, number of PMCs, group id, and context id.
- `struct amd_uncore`: top-level descriptor for each uncore family (`DF`, `L3`, `UMC`) with scan/init/move/free callbacks and discovered PMU instances.
- Common lifecycle helpers: `amd_uncore_add()`, `amd_uncore_del()`, `amd_uncore_start()`, `amd_uncore_stop()`, `amd_uncore_read()`, `amd_uncore_ctx_init()`, `amd_uncore_ctx_move()`, and `amd_uncore_ctx_free()`.
- Type-specific logic: `amd_uncore_df_*`, `amd_uncore_l3_*`, and `amd_uncore_umc_*`.

## Control Flow
Initialization begins in `amd_uncore_init()`. It validates vendor and topology support, records whether PerfMonV2 is available, allocates per-CPU discovery storage for each uncore type, and installs CPU hotplug callbacks for prepare, starting, and online phases.

Per-CPU startup is split across hotplug hooks:
- scan callbacks discover topology and counter counts into `uncore->info`;
- init callbacks allocate/register PMU instances the first time a type is seen;
- move/free callbacks keep contexts attached to valid CPUs as topology changes.

The generic event path starts with `amd_uncore_event_init()`, then type-specific event init functions mask the config according to the PMU family:
- DF uses NB or PerfMonV2 DF raw masks;
- L3/L2 applies raw event masks and may synthesize default slice/thread/core selections;
- UMC uses the PerfMonV2 UMC mask.

`amd_uncore_add()` allocates a counter slot inside the current context, computes `config_base`, `event_base`, and `event_base_rdpmc`, marks the event stopped, and optionally starts it. `amd_uncore_start()` and `amd_uncore_umc_start()` enable the corresponding control MSR and start the hrtimer if this is the first active event. `amd_uncore_stop()` disables the MSR, optionally performs a final software read, and stops the hrtimer when the context becomes idle.

Periodic reads are driven by `amd_uncore_hrtimer()`, which walks the active bitmap and invokes each event’s PMU read callback. `amd_uncore_read()` handles counters that can be read via `RDPMC` or directly via MSR. `amd_uncore_umc_read()` is specialized for saturating UMC counters: it checks the high overflow bit, proactively resets saturated counters to zero, and computes the delta with a wider shift.

PMU registration is type-specific:
- DF registers one system-wide PMU named `amd_df` or `amd_nb`.
- L3/L2 registers one system-wide PMU named `amd_l3` or `amd_l2`.
- UMC may register multiple PMUs (`amd_umc_<index>`) depending on active-mask grouping discovered via CPUID.

Cleanup in `amd_uncore_exit()` removes hotplug states, frees per-CPU discovery state, unregisters every created PMU, frees per-PMU contexts, and releases the PMU arrays.

## Dependencies
- Linux perf core, per-CPU allocation, hrtimers, CPU hotplug, topology, cpumasks, and module infrastructure.
- x86 MSR and CPUID interfaces, including `EXT_PERFMON_DEBUG_FEATURES`, NB/L3/UMC control and counter MSRs, and feature bits such as `X86_FEATURE_PERFMON_V2`, `X86_FEATURE_PERFCTR_NB`, `X86_FEATURE_PERFCTR_LLC`, and `X86_FEATURE_TOPOEXT`.
- Shared x86 perf definitions for raw event masks and enable bits.
- Userpage update support through `perf_event_update_userpage()`.

## Integration Points
- Registers multiple independent perf PMUs with `perf_pmu_register()`, each exposing PMU-specific format attributes and a `cpumask` sysfs file.
- Integrates with CPU hotplug so PMU contexts follow representative CPUs instead of being tied to a single core permanently.
- Relies on the generic x86 perf core to drive PMU callbacks, while this file handles uncore-specific discovery and read semantics.

## Risks
- The context model is topology-sensitive; mistakes in `gid`/`cid` discovery or migration can bind events to the wrong hardware instance.
- Counter allocation is optimistic and lock-light, using `try_cmpxchg()` on per-context slots; subtle races would manifest as `-EBUSY` churn or event misassignment.
- Uncore counters are polled by hrtimer instead of interrupt-driven overflow handling, so long update intervals risk missing large deltas or delaying visibility.
- UMC overflow handling depends on proactively resetting before saturation; incorrect threshold interpretation would silently distort counts.
- Sysfs format arrays are patched during init based on family/version, so incomplete initialization paths can expose partially wrong event encodings.

## Test/Build Signals
- Build success exercises a broad interface surface: perf PMU callbacks, CPU hotplug states, hrtimer APIs, topology helpers, and AMD-specific perf constants.
- Runtime success should show family-appropriate PMU names (`amd_df`/`amd_nb`, `amd_l3`/`amd_l2`, `amd_umc_*`) and counter counts in kernel logs.
- Functional signals include proper event acceptance per PMU type, stable `cpumask` exposure, counter reads via RDPMC or MSR as appropriate, and correct behavior across CPU online/offline transitions.
