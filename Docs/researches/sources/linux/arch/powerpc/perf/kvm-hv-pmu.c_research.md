# Research: sources/linux/arch/powerpc/perf/kvm-hv-pmu.c

## Purpose
This file implements a system-wide perf PMU named `kvm-hv` that exposes nested-KVM host-wide accounting statistics, such as guest heap and page-table usage, on Book3S HV systems running nestedv2. It is not a hardware counter PMU; it periodically fetches host statistics from a guest-state buffer interface and maps them into perf counters.

## Important APIs/data structures
- `enum kvmppc_pmu_eventid` defines the supported event IDs: heap usage, heap high-water mark, page-table size, page-table size max, and page-table reclaim count.
- `struct kvmppc_hostwide_stats l0_stats` stores the decoded current values returned from the host.
- `gsm_l0_stats`, `gsb_l0_stats`, and `gsp_l0_stats` hold the guest-state message, transport buffer, and parser used to communicate with the L0 host.
- `kvmppc_update_l0_stats()` performs the receive/parse/refresh cycle under `lock_l0_stats`.
- `kvmppc_pmu` is the registered `struct pmu`, marked `PERF_PMU_SCOPE_SYS_WIDE` and `PERF_PMU_CAP_NO_INTERRUPT`.

## Control flow
- Module init enters `kvmppc_register_pmu()`. It only proceeds when `kvmhv_is_nestedv2()` is true, initializes the host-wide guest-state machinery with `kvmppc_init_hostwide()`, then registers the PMU.
- `kvmppc_init_hostwide()` allocates a guest-state message object, includes all needed stat IDs, allocates the backing guest-state buffer, and pre-fills request contents through `kvmppc_gsm_fill_info()`.
- Perf event creation runs through `kvmppc_pmu_event_init()`, which checks PMU type and event ID bounds, then zeroes `prev_count` and `count`.
- Reading and starting events call `kvmppc_pmu_event_update()`. That function locks the shared state, refreshes `l0_stats` from the host, selects the stat field matching `event->attr.config`, and accumulates only positive deltas into `event->count`.
- Module exit calls `kvmppc_unregister_pmu()`, which frees the guest-state objects and unregisters the PMU if it had been registered.

## Dependencies
- Linux perf core, kernel/module infrastructure, and spinlocks.
- KVM Book3S HV guest-state-buffer APIs such as `kvmppc_gsm_new()`, `kvmppc_gsb_new()`, `kvmppc_gsb_recv()`, `kvmppc_gse_parse()`, and the GSID helpers.
- Nested-HV capability detection through `kvmhv_is_nestedv2()`.

## Integration points
- Exposes sysfs `events/` and `format/` groups for perf userspace under the PMU name `kvm-hv`.
- Integrates with the KVM guest-state messaging layer rather than raw hardware PMU programming.
- Uses perf’s system-wide software-context PMU model, making it schedulable like a synthetic counting PMU.

## Risks
- All events share one global stats snapshot guarded by a single spinlock, so read-heavy perf use can serialize on the same host query path.
- The counter model assumes host-wide stats are monotonic enough for delta accumulation; decreases are ignored rather than represented.
- PMU availability is gated entirely on nestedv2 support, so behavior changes with KVM mode rather than CPU generation.
- Any incompatibility in the guest-state buffer schema or GSID set breaks all events at once.

## Test/build signals
- Build signals include module init/exit registration and successful linkage against KVM guest-state buffer helpers.
- Runtime signals include the `Registered kvm-hv pmu` log, a non-`-1` PMU type after `perf_pmu_register()`, and readable sysfs events.
- Failure signals include `-EOPNOTSUPP` on non-nestedv2 systems, allocation failures during hostwide initialization, and `-ENOENT` for invalid event IDs or parsing failures.
