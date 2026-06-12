# Research: sources/linux/arch/sparc/kernel/perf_event.c

## Purpose
Implements sparc64 PMU support for Linux perf events. It defines chip-specific event maps, manages per-CPU scheduled hardware events, arbitrates PMU ownership with the NMI watchdog, handles overflow NMIs, and collects kernel/user callchains.

## Important APIs/data structures
- `struct cpu_hw_events`: per-CPU scheduled event state, encoded events, assigned indices, software PCR image, and transaction state.
- `struct perf_event_map` and `struct sparc_pmu`: describe event encodings, counter constraints, PCR layout, and per-chip PMU operations.
- PMU implementations: `ultra3_pmu`, `niagara1_pmu`, `niagara2_pmu`, `niagara4_pmu`, `sparc_m7_pmu`.
- Counter operations: `sparc_perf_event_update()`, `sparc_perf_event_set_period()`, `sparc_pmu_enable_event()`, `sparc_pmu_disable_event()`.
- Scheduling/control: `sparc_check_constraints()`, `check_excludes()`, `collect_events()`, `sparc_pmu_add()`, `sparc_pmu_del()`, `sparc_pmu_start()`, `sparc_pmu_stop()`, transaction helpers, and `struct pmu pmu`.
- PMU ownership: `perf_event_grab_pmc()`, `perf_event_release_pmc()`, `perf_stop_nmi_watchdog()`.
- NMI handling: `perf_event_nmi_handler()`.
- Callchains: `perf_callchain_kernel()`, `perf_callchain_user_64()`, `perf_callchain_user_32()`, `perf_callchain_user()`.

## Control flow
- `init_hw_perf_events()` calls `pcr_arch_init()`, selects a supported PMU via `supported_pmu()`, registers the `cpu` PMU, and installs an NMI notifier.
- `event_init` validates event type and chip-specific encoding, computes `event_base`/`config_base`, checks grouping constraints, and grabs PMU ownership away from the NMI watchdog if necessary.
- `add`/`del` maintain `cpu_hw_events`; enabling computes or recomputes PCR state, assigns counters, writes hardware PCRs/PICs, and starts events.
- Overflow NMIs arrive through `perf_event_nmi_handler()`, which clears TOE/overflow state, updates counts, reloads periods, and invokes `perf_event_overflow()` for expired events.
- Callchain helpers walk kernel or user stacks carefully with trap-frame and 32/64-bit awareness.

## Dependencies
- Generic perf core, NMI/watchdog support, `pcr_ops` from `pcr.c`, SPARC stack and register layout helpers, uaccess/pagefault control, ftrace graph support.

## Integration points
- Registers a Linux PMU named `cpu`.
- Shares the performance counters with the NMI watchdog and coordinates via `active_events` and `nmi_active`.
- Uses `pcr_ops` as the architecture-specific hardware access layer selected in `pcr.c`.

## Risks
- Older PMUs have counter-placement conflicts and shared-control-register quirks; this file encodes substantial scheduling logic to avoid impossible combinations.
- Hypervisor tracing is intentionally disabled on T4+ because overflow delivery becomes unreliable.
- Raw-event users must provide architecture-specific encodings directly.
- Callchain walkers depend on stack-format correctness and carefully preserve fault state around inatomic user accesses.

## Test/build signals
- Boot-time log reports whether the PMU type is supported.
- Runtime validation is real perf event creation, counting, sampling, and NMI overflow handling.
- No explicit tests are present; failures typically surface as unsupported events, bad counts, or missing samples.
