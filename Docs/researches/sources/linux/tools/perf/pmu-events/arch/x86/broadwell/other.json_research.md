# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/other.json

## Purpose

`other.json` is a small Broadwell core PMU event table for events that do not fit the larger memory, pipeline, cache, or virtual-memory files. It defines four aliases for privilege-level cycle accounting and lock-related stalls.

The entries let perf users count cycles spent in ring 0, rings 1 through 3, transitions into ring-0 active intervals, and expensive split-lock or uncacheable-lock duration.

## Important APIs and Data Structures

The file is a JSON array of four event dictionaries:

- `CPL_CYCLES.RING0` counts unhalted core cycles while the thread is in ring 0.
- `CPL_CYCLES.RING0_TRANS` counts intervals between processor halts while the thread is in ring 0; it adds `CounterMask` `1` and `EdgeDetect` `1`.
- `CPL_CYCLES.RING123` counts unhalted core cycles while the thread is in rings 1, 2, or 3.
- `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` counts cycles where L1 and L2 are locked due to uncacheable or split-lock behavior.

Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. All four events are available on counters `0,1,2,3`.

## Control Flow

There is no executable control flow. Perf parses the array and exposes each object as a named event alias.

At runtime, perf resolves the alias, programs the event select and unit mask, applies `CounterMask` and `EdgeDetect` for `CPL_CYCLES.RING0_TRANS`, and reports counts under the selected event name.

## Dependencies

The file depends on Broadwell core PMU support for event `0x5C` privilege-level cycles and event `0x63` lock cycles. It also depends on perf's parser preserving optional `CounterMask` and `EdgeDetect` fields because those fields change the meaning of `CPL_CYCLES.RING0_TRANS`.

The semantic meaning of the privilege rings is tied to x86 privilege-level execution. The lock event depends on Broadwell's ability to account cycles where cache hierarchy locks are asserted.

## Integration Points

These aliases integrate with operating-system overhead, privilege-level, and lock-contention analysis workflows. Metrics or scripts can combine `CPL_CYCLES.RING0` and `CPL_CYCLES.RING123` with total cycles to estimate kernel versus non-kernel execution time.

`LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` is a diagnostic integration point for code or kernel paths that trigger split locks or uncacheable locked accesses, which have severe performance costs.

## Risks

The small size of the file makes structural risk low, but optional qualifier fields matter. Dropping `CounterMask` or `EdgeDetect` from `CPL_CYCLES.RING0_TRANS` would change it from interval counting into a different cycle-style measurement.

Privilege-level cycle events can be misleading if interpreted without understanding halted time, kernel entry/exit behavior, virtualization, or sampling privilege filters. The lock-duration event is sensitive to rare but high-impact behavior, so zero counts do not prove absence under all workloads.

## Test and Build Signals

Useful signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/other.json` reports 4 entries.
- All four entries include `PublicDescription`.
- Exactly one entry has `CounterMask` and `EdgeDetect`, matching `CPL_CYCLES.RING0_TRANS`.
- Perf table generation should expose `CPL_CYCLES.RING0`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` in `perf list` for Broadwell.
