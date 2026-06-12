# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-memory.json

## Purpose

`uncore-memory.json` defines Arrow Lake memory-controller uncore events for perf. It contains 18 events covering free-running memory controller request counters, CAS reads and writes, activate/precharge behavior, read/write/total data movement, and DRAM thermal state signals.

The file is the architecture-specific source for package-level memory bandwidth and memory-controller activity events.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, and `PerPkg`. Two thermal events also carry `Experimental: 1`.

The unit split is 12 `iMC` events, 3 `imc_free_running_0` events, and 3 `imc_free_running_1` events. Free-running events include `UNC_MC0_RDCAS_COUNT_FREERUN`, `UNC_MC0_TOTAL_REQCOUNT_FREERUN`, `UNC_MC0_WRCAS_COUNT_FREERUN`, and the matching `UNC_MC1_*` variants. Programmable `iMC` events include `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, `UNC_M_RD_DATA`, `UNC_M_WR_DATA`, and `UNC_M_TOTAL_DATA`.

## Control Flow

There is no executable flow in the file. Perf generation parses the JSON, creates uncore event descriptors, and binds them to the proper memory-controller PMU units. Runtime selection programs `iMC` events or reads the free-running controller PMU as appropriate, then reports counts at package scope.

## Dependencies

The file depends on perf uncore PMU support for `iMC`, `imc_free_running_0`, and `imc_free_running_1`. It also depends on correct package-level handling through `PerPkg: 1`.

Memory bandwidth metrics depend on these event names and on the semantics in `PublicDescription`, especially where CAS commands can represent 32-byte or 64-byte transfers. Thermal events depend on platform support and are explicitly marked experimental.

## Integration Points

This table integrates with Arrow Lake memory bandwidth analysis in `perf stat`, uncore event listing, and any metric JSON that references uncore memory activity. It complements core-side load/store events by measuring traffic at the memory-controller boundary.

The free-running units are an important integration distinction. They are not interchangeable with programmable `iMC` counters, so generated perf tables must preserve the unit names exactly.

## Risks

The major risk is confusing free-running controller counters with programmable iMC events. They use different units and often different counter constraints, so a unit typo can make an event unschedulable or incorrectly collected.

Data movement events can be misinterpreted if consumers assume a fixed byte width without checking the public descriptions. Thermal events are experimental and may not be stable across systems or kernel support levels.

## Test and Build Signals

Validation signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-memory.json` reports 18 entries.
- Unit counts are 12 `iMC`, 3 `imc_free_running_0`, and 3 `imc_free_running_1`.
- Two entries, `UNC_M_DRAM_THERMAL_HOT` and `UNC_M_DRAM_THERMAL_WARM`, are marked experimental.
- The file contains expected CAS/data events such as `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, `UNC_M_RD_DATA`, `UNC_M_WR_DATA`, and `UNC_M_TOTAL_DATA`.
- Perf generation should parse all entries and preserve uncore unit names.
- Runtime smoke tests should check `perf list` visibility and collection of a representative programmable event and a representative free-running event on matching hardware.
