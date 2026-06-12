# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/floating-point.json

## Purpose

This JSON file defines Elkhart Lake PMU events related to floating-point divider activity and floating-point assists. It gives perf symbolic names for measuring floating-point divide pressure and machine clears caused by floating-point assistance.

The file contains three event records: `CYCLES_DIV_BUSY.FPDIV`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`.

## Important APIs/Data Structures

The file is a JSON array of event objects using `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and sometimes `PublicDescription` or `PEBS`. The events are constrained to generic counters `0,1,2,3`.

`CYCLES_DIV_BUSY.FPDIV` measures cycles during which the floating-point divider is busy. `MACHINE_CLEARS.FP_ASSIST` measures machine clears due to floating-point assists. `UOPS_RETIRED.FPDIV` measures retired divide operations and is marked PEBS-capable.

## Control Flow

Perf consumes this file through the standard pmu-events generation path. Runtime flow is direct event-name lookup: a user selects one of the floating-point event names, perf maps it to its event code and umask, and the x86 PMU counts matching hardware events.

There is no procedural logic in the JSON. The semantic grouping is by file location and event naming.

## Dependencies

This file depends on the Elkhart Lake core PMU supporting the listed event encodings and on perf's parser supporting `PEBS` for the retired-uop event. It also depends on `counter.json` for the available generic counter count.

The events conceptually relate to pipeline diagnostics because divider busy cycles and FP assists can contribute to backend stalls, bad speculation, or instruction retirement bottlenecks, but this file does not define derived metrics itself.

## Integration Points

The records integrate with `perf list` under floating-point or PMU event categories and with `perf stat -e` or `perf record -e` commands that target these event names. `UOPS_RETIRED.FPDIV` can integrate with precise sampling workflows because it is PEBS-capable.

These events can also be referenced by future metric formulas, although the current Elkhart Lake metrics file does not reference them directly.

## Risks

Small files are easy to overlook during schema or naming changes. Mislabeling `FPDIV` events can mislead analysis of divide-heavy workloads because cycles-busy and retired-uop counts are related but not interchangeable.

The `MACHINE_CLEARS.FP_ASSIST` event should be interpreted carefully because a machine clear is a pipeline recovery event, not just a count of assisted instructions. PEBS availability must match hardware support or precise sampling requests may fail.

## Test/Build Signals

The source-level signal is that the file parses as a three-record JSON array with the expected floating-point event names. Build validation is successful pmu-events table generation. Runtime smoke tests include `perf stat -e CYCLES_DIV_BUSY.FPDIV,UOPS_RETIRED.FPDIV` on Elkhart Lake hardware and, where supported, a `perf record` precise-sampling check for `UOPS_RETIRED.FPDIV`.
