# Research: sources/linux/arch/powerpc/perf/8xx-pmu.c

## Purpose
Provides a minimal perf PMU implementation for PowerPC 8xx processors. It exposes cycle, instruction, and ITLB/DTLB miss counters to perf using a mix of hardware registers, software-maintained counters, and runtime text patching.

## Important APIs/data structures
- `event_type()`: maps perf event attributes to the small set of supported 8xx events.
- `get_insn_ctr()`: reconstructs an instruction count from `instruction_counter` and `SPRN_COUNTA`.
- PMU callbacks: `mpc8xx_pmu_event_init()`, `mpc8xx_pmu_add()`, `mpc8xx_pmu_read()`, `mpc8xx_pmu_del()`.
- `struct pmu mpc8xx_pmu`: registers the callbacks and advertises `NO_INTERRUPT` / `NO_NMI`.
- Global counters and references: `instruction_counter`, `itlb_miss_counter`, `dtlb_miss_counter`, plus per-event reference counters for enabling/disabling instrumentation.

## Control flow
- Event initialization validates that the requested event is one of the supported hardware or cache aliases.
- Adding an event snapshots the current underlying counter state into `event->hw.prev_count` and enables extra instrumentation if this is the first user of instruction or TLB-miss counting.
- Reads compute deltas relative to `prev_count`, handling wraparound differently for cycle, instruction, and miss counters, then accumulate into `event->count`.
- Deletion performs a final read and disables special instrumentation when the last user goes away, restoring patched instruction sites where needed.
- `init_mpc8xx_pmu()` initializes the relevant SPRs and registers the PMU at boot via `early_initcall`.

## Dependencies
- Uses `patch_branch_site()` / `patch_instruction_site()` to dynamically enable or disable ITLB/DTLB miss counting hooks.
- Depends on 8xx-specific SPRs such as `SPRN_ICTRL`, `SPRN_COUNTA`, and timebase access via `get_tb()`.
- Relies on external assembly-visible symbols for patched miss handlers and on exported miss/instruction counters.

## Integration points
- Registers as the `"cpu"` perf PMU with `PERF_TYPE_RAW`, so generic perf userspace sees it as the core PMU on 8xx systems.
- Cache-event aliases map perf’s generic cache API onto ITLB/DTLB miss counters.
- Dynamic text patching ties this file to exception/miss handler code elsewhere in the PowerPC tree.

## Risks
- The implementation is intentionally narrow; unsupported raw events return errors rather than degrading gracefully.
- Correctness of instruction counting depends on synchronizing an atomic software counter with a hardware register snapshot.
- Runtime patching for TLB misses is fragile if patch sites or handler assumptions change.
- The PMU declares no interrupt support, so sampling-oriented perf features are not available here.

## Test/build signals
- `early_initcall(init_mpc8xx_pmu)` shows it is boot-time architecture PMU setup.
- The PMU advertises `PERF_PMU_CAP_NO_INTERRUPT | PERF_PMU_CAP_NO_NMI`, signaling counting-only support.
- Tight coupling to text patching and 8xx SPR usage implies build validation is architecture/config specific.
