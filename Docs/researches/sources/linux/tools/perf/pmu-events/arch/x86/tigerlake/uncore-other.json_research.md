# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/uncore-other.json

## Purpose

`uncore-other.json` defines the Tiger Lake fixed uncore clock event. It supplies the package-level UCLK cycle counter used as a timing/reference source for uncore analysis.

## Important APIs/Data Structures

The file contains one event descriptor:

- `EventName`: `UNC_CLOCK.SOCKET`
- `BriefDescription`: identifies it as a 48-bit fixed counter for UCLK cycles.
- `Counter`: `FIXED`
- `EventCode`: `0xff`
- `Unit`: `CLOCK`
- `PerPkg`: `1`

Unlike programmable uncore events, the descriptor binds to a fixed counter rather than a numbered programmable slot.

## Control Flow

Perf exposes `UNC_CLOCK.SOCKET` as a package-scoped uncore event. When selected, it opens the `CLOCK` uncore PMU fixed counter and reads socket UCLK cycles. Higher-level metrics can divide other uncore counts by this clock count or use it to estimate uncore frequency and utilization.

## Dependencies

The descriptor depends on Tiger Lake providing a `CLOCK` uncore PMU unit with a fixed UCLK cycle counter. It also depends on perf preserving the `FIXED` counter type rather than treating it as a programmable counter index.

## Integration Points

This event is a reference point for uncore-related perf output and can support formulas in `tgl-metrics.json`, especially uncore frequency and package-level system metrics. It complements `uncore-interconnect.json` and `uncore-memory.json` by providing the clock denominator for package uncore event rates.

## Risks

Because this is a 48-bit fixed counter, long-running measurements must handle wraparound correctly. Misclassifying the counter as programmable would make event scheduling fail or select the wrong hardware resource. The unit name must match the PMU exposed by the kernel on Tiger Lake systems.

## Test/Build Signals

Validation signals include successful JSON parsing, `perf list` showing `UNC_CLOCK.SOCKET`, and `perf stat -e UNC_CLOCK.SOCKET` opening a package-level fixed counter on Tiger Lake. Runtime counts should advance with elapsed time and be usable as a stable denominator for uncore rate calculations.
