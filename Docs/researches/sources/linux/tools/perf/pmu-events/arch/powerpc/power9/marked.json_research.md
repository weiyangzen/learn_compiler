# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/marked.json

## Purpose

This file defines 125 POWER9 PMU events associated with marked instructions and sampled execution, plus related memory, translation, cache reload, radix page walk cache, instruction fetch, and completion-stall counters. The marked events allow perf to attribute sampled instruction behavior to latency, source, completion, dispatch, and pipeline states.

## Important APIs/Data Structures

The source is a JSON array of event descriptor objects with `EventCode`, `EventName`, and `BriefDescription`.

Important marked-event families include `PM_MRK_INST*` for marked instruction lifecycle state, `PM_MRK_DATA_FROM_*` for marked load reload source and latency, `PM_MRK_DPTEG_FROM_*` for marked data-side PTE reload sources, `PM_MRK_ST_*` for marked store behavior, and `PM_MRK_LD_*` for marked load miss exposure. The file also includes non-marked supporting events such as `PM_DATA_FROM_*`, `PM_INST_FROM_*`, `PM_RADIX_PWC_*`, `PM_CMPLU_STALL_*`, and queue occupancy counters.

The descriptor structure is flat. The event-name prefix and description carry the semantic grouping.

## Control Flow

No executable control flow exists in the file. Perf tooling reads each JSON object, registers the event name and code, and makes the description available for list or help output.

The user-facing flow is typically sampling oriented: configure a marked or random instruction sampling event, collect counts or samples, and interpret the associated marked data, instruction, translation, or stall counter. That sampling behavior is implied by the `PM_MRK_*` descriptions but implemented outside this JSON file.

## Dependencies

The file depends on POWER9 PMU support for marked instruction events and on perf's event parser accepting standard `EventCode`, `EventName`, and `BriefDescription` keys.

It also depends on the semantics of radix page walk cache levels, local/remote/distant cache and memory sources, instruction fetch sources, and completion-stall classifications. Several descriptions mention Radix Page Translation and distinguish PTE reloads from PDE reloads, so correct interpretation depends on the active translation mode.

## Integration Points

The file integrates with perf event listing and counting for POWER9. Its marked-instruction counters are natural inputs for sampled latency investigations and for metrics that separate ordinary counts from marked or random sampling events.

It intersects with memory and translation files through shared source vocabulary such as `L2`, `L3`, `LMEM`, `RMEM`, `DL2L3`, and `RADIX_PWC`. It also intersects with pipeline analysis through `PM_CMPLU_STALL_*`, dispatch, and completion events.

## Risks

This file is large and heterogeneous. The marked prefix is not universal, so users may assume the file contains only `PM_MRK_*` entries and miss supporting events.

Marked event semantics differ from regular completed instruction or demand-load counts. Treating marked events as whole-program counts would produce incorrect conclusions.

Radix-specific descriptions note exclusions such as PDE reloads not being included in some PTE reload counts. Those caveats are important for metrics and documentation that compare translation behavior across modes.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 125 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Useful validation includes JSON syntax checks, duplicate-name checks, non-empty event-code checks, and perf PMU event generation. Sampling-oriented events also deserve runtime validation on POWER9 hardware because the event descriptions distinguish marked instruction lifecycle states that cannot be verified by syntax alone.
