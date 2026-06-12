# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-memory.json

## Purpose

`uncore-memory.json` defines Alder Lake uncore memory-controller PMU events. It covers memory-controller free-running read/write CAS counters, DRAM ACT/CAS commands, memory-controller clock ticks, DRAM page hit/miss/empty behavior, thermal status, prefetch reads, precharge idle/page-miss counts, and VC read/write request counts.

The file contains 25 records, all package-scoped with `PerPkg: 1`. Units include `iMC`, `imc_free_running_0`, and `imc_free_running_1`.

## Important APIs and Data Structures

The file is a JSON array of uncore event dictionaries. Important fields are:

- `EventName`: public alias such as `UNC_M_CAS_COUNT_RD` or `UNC_MC0_RDCAS_COUNT_FREERUN`.
- `BriefDescription` and selected `PublicDescription`: user-facing descriptions.
- `EventCode`: raw uncore event code.
- `UMask`: present on the free-running controller counters.
- `Counter`: allowed uncore counter number or list.
- `Unit`: `iMC` or a specific free-running IMC unit.
- `PerPkg`: package-level scope marker.

The event families include `UNC_MC0_*_FREERUN`, `UNC_MC1_*_FREERUN`, `UNC_M_ACT_COUNT_*`, `UNC_M_CAS_COUNT_*`, `UNC_M_CLOCKTICKS`, `UNC_M_DRAM_PAGE_*`, `UNC_M_DRAM_THERMAL_*`, `UNC_M_PREFETCH_RD`, `UNC_M_PRE_COUNT_*`, and `UNC_M_VC*_REQUESTS_*`.

## Control Flow

The file is data only. Perf's flow is:

1. Generate uncore memory-controller event aliases from the JSON.
2. Match each alias to `iMC` or the appropriate free-running IMC PMU unit.
3. Program the event code, umask, and counter where applicable.
4. Collect package-level memory-controller counts.
5. Use counts directly or in derived bandwidth, page-locality, thermal, and memory-controller activity metrics.

Free-running counter entries differ from ordinary programmable `iMC` events by unit and counter assignment.

## Dependencies

The file depends on perf support for Alder Lake uncore memory-controller PMUs and free-running IMC counter units. It also depends on perf preserving package scope and unit names exactly; `iMC`, `imc_free_running_0`, and `imc_free_running_1` are not interchangeable.

Metrics that compute memory bandwidth can depend on CAS read/write counters. Page behavior and thermal metrics can depend on the `UNC_M_DRAM_PAGE_*` and `UNC_M_DRAM_THERMAL_*` events.

## Integration Points

The records integrate with `perf list` uncore discovery and `perf stat` package-level memory-controller measurement. The read/write CAS free-running events are direct inputs to bandwidth analysis because descriptions specify 64-byte DRAM read/write requests.

The `UNC_M_CLOCKTICKS` event integrates as a denominator for controller-rate metrics. Page hit/miss/empty and precharge events integrate with memory locality and DRAM efficiency analysis.

## Risks

Package-level scope is easy to misread. Treating these as per-core events will misrepresent bandwidth and request rates.

Free-running units use fixed counter assignments and special unit names. Moving those records to the generic `iMC` unit or changing counters would break collection.

Read and write request descriptions differ in how same cache-line writes can combine into a single 64-byte DRAM transfer. Metrics must not assume every write request maps one-to-one with a higher-level store.

## Test and Build Signals

Useful checks include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-memory.json` succeeds.
- The file contains 25 records and 25 unique event names.
- All records have `PerPkg: 1`.
- Units are `iMC`, `imc_free_running_0`, and `imc_free_running_1`.
- Representative aliases include `UNC_MC0_RDCAS_COUNT_FREERUN`, `UNC_MC1_WRCAS_COUNT_FREERUN`, `UNC_M_CAS_COUNT_RD`, `UNC_M_CLOCKTICKS`, and `UNC_M_DRAM_PAGE_MISS_RD`.
- Perf generation should preserve free-running units and package scope.
