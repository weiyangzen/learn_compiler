# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/cache.json

## Purpose

This file defines Ice Lake core cache and memory access events for Linux `perf`. It contains 109 event descriptors covering L1D miss behavior, L2 line and request events, LLC load outcomes, retired memory instructions, offcore requests, offcore response (`OCR`) events, outstanding offcore request cycles, software prefetch accesses, and store queue miscellaneous events.

The file lets perf expose names such as `L2_RQSTS.ALL_DEMAND_DATA_RD`, `MEM_LOAD_RETIRED.L3_MISS`, `OCR.DEMAND_DATA_RD.L3_HIT.SNOOP_MISS`, and `OFFCORE_REQUESTS_OUTSTANDING.CYCLES_WITH_DATA_RD` for Ice Lake systems.

## Important APIs/Data Structures

The JSON array is a list of PMU event objects. Important fields are:

- `EventName`: symbolic event name grouped into families such as `L1D_PEND_MISS`, `L2_RQSTS`, `MEM_LOAD_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, and `SW_PREFETCH_ACCESS`.
- `EventCode` and `UMask`: core PMU raw encoding.
- `Counter`: allowed counters. Some events have broader generic counter use, while offcore response events are constrained by their hardware requirements.
- `CounterMask` and `EdgeDetect`: cycle-threshold semantics for selected events, notably pending-miss and outstanding-request cycle events.
- `Data_LA`: marks load-address related memory events.
- `MSRIndex` and `MSRValue`: offcore response selector programming, especially for `OCR.*` events using MSRs `0x1a6,0x1a7`.
- `Deprecated`: marks older event aliases such as `L2_RQSTS.MISS` and `L2_RQSTS.REFERENCES`.
- `SampleAfterValue`: default sampling periods.
- `BriefDescription` and `PublicDescription`: perf-facing descriptions.

The largest family is `OCR` with 45 entries. Other major families include `L2_RQSTS` with 15 entries, `MEM_INST_RETIRED` with 8, `MEM_LOAD_RETIRED` with 7, and `OFFCORE_REQUESTS_OUTSTANDING` with 6.

## Control Flow

This file is declarative. Perf's data path is:

1. PMU event tooling parses the Ice Lake cache JSON.
2. Generated tables retain raw encodings, counter constraints, sampling defaults, deprecation markers, load-address markers, and MSR selector metadata.
3. Runtime lookup resolves event names to event programming data.
4. For ordinary events, perf programs core PMU event select and mask registers.
5. For `OCR` offcore response events, perf also programs the listed offcore response MSRs with `MSRValue`.
6. Perf reports counts and applies descriptions/deprecation metadata in user-facing output.

The offcore response events encode request type and response class in `MSRValue`; this is the central control-like axis in the file.

## Dependencies

The file depends on perf's PMU event schema, Ice Lake architecture mapping, and kernel support for Ice Lake core PMU and offcore response MSR programming. It also depends on perf preserving special fields such as `MSRIndex`, `MSRValue`, `Data_LA`, `CounterMask`, `EdgeDetect`, and `Deprecated`.

Offcore response events require the hardware and kernel to support the listed offcore response MSRs. Load-address sampling semantics depend on `Data_LA` handling in perf tooling.

## Integration Points

Integration points include:

- Perf build-time PMU event table generation.
- Runtime perf event lookup for Ice Lake core PMU events.
- Offcore response configuration through MSR selector fields.
- Perf list output, where deprecated aliases and public descriptions guide users.
- Memory hierarchy analysis tooling that groups L1/L2/LLC, retired-memory, prefetch, and offcore events.

## Risks

Special-field handling is the main risk. A parser that ignores `MSRIndex` or `MSRValue` would make `OCR` events meaningless even though the JSON is syntactically valid. Ignoring `CounterMask` or `EdgeDetect` changes cycle-counting semantics for events such as full fill-buffer periods or cycles with outstanding offcore requests.

The file contains deprecated aliases. Downstream tooling should avoid recommending deprecated names when non-deprecated replacements exist. The `Data_LA` marker must be preserved for tools that rely on data linear address sampling.

Offcore `MSRValue` constants are dense and similar. Copy/paste errors can route an event to a different request or snoop-response class without causing schema failures.

## Test/Build Signals

The file parsed successfully with `jq`, contains 109 event objects, and exposes schema fields including `CounterMask`, `Data_LA`, `Deprecated`, `EdgeDetect`, `MSRIndex`, and `MSRValue`. There are 72 entries with at least one special field among deprecation, MSR programming, load-address marking, counter mask, or edge detection. Useful validation signals are successful perf PMU event generation, accepted offcore response MSR metadata, and expected `perf list` output for `OCR`, `L2_RQSTS`, `MEM_LOAD_RETIRED`, and `OFFCORE_REQUESTS_OUTSTANDING`.

