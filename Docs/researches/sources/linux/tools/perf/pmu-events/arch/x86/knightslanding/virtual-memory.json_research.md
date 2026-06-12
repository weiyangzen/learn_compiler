# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/virtual-memory.json

## Purpose

This JSON file defines Intel Knights Landing core PMU events related to virtual-memory behavior. It gives perf named events for retired load uops that miss the DTLB and for page-walk cycles or completed page walks on the data side, instruction side, or both.

The file contains 7 event descriptors: one `MEM_UOPS_RETIRED` DTLB-miss event and six `PAGE_WALKS` events.

## Important APIs/Data Structures

The file is a JSON array of perf event descriptors. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and optional precision fields such as `PEBS`, `Data_LA`, `EdgeDetect`, and `PublicDescription`.

Key events are:

- `MEM_UOPS_RETIRED.DTLB_MISS_LOADS`: precise retired load uops that caused DTLB misses. It uses `PEBS: 1` and `Data_LA: 1`, making it suitable for precise sampling with data linear address support.
- `PAGE_WALKS.CYCLES`: cycles when either data-side or instruction-side page walks are in progress.
- `PAGE_WALKS.D_SIDE_CYCLES` and `PAGE_WALKS.I_SIDE_CYCLES`: page-walk busy cycles split by data-side and instruction-side walkers.
- `PAGE_WALKS.D_SIDE_WALKS`, `PAGE_WALKS.I_SIDE_WALKS`, and `PAGE_WALKS.WALKS`: edge-detected walk counts for completed or started page walks, depending on the hardware event semantics in the description.

All descriptors are constrained to counters `0,1`.

## Control Flow

There is no executable control flow in this JSON file. Perf's build tooling parses the table and generates event lookup data for Knights Landing. Runtime event selection maps each name to event code `0x04` or `0x05`, the relevant unit mask, edge-detect or PEBS flags, and the counter constraint.

The event family structure matters for measurement flow: cycle events count duration while edge-detected events count transitions or walks. Users should choose one based on whether they need page-walk latency pressure or walk frequency.

## Dependencies

The descriptors depend on the perf pmu-events schema, Knights Landing core PMU encodings for DTLB miss and page-walk events, and kernel/perf support for PEBS and data linear address capture on the precise load-DTLB event.

Speculative execution is part of the hardware semantics. The cycle events state that page walks started on speculative paths are included, so consumers depend on this behavior when interpreting counts.

## Integration Points

The file integrates with perf's Knights Landing x86 core event map. It supplies event names for `perf list`, `perf stat`, and `perf record`, and can feed higher-level metrics that estimate TLB miss cost or page-walk pressure.

`PEBS` and `Data_LA` are important integration points for sampling workflows because they let perf request precise samples and record the faulting or missed data address for load-side DTLB misses when supported.

## Risks

The main risk is confusing page-walk cycles with page-walk counts. `PAGE_WALKS.*_CYCLES` measure active cycles, while `PAGE_WALKS.*_WALKS` use `EdgeDetect: 1` and measure occurrences. Combining them without care can produce invalid ratios.

Another risk is the inclusion of speculative page walks in the cycle events. These counts may be higher than architecturally retired memory behavior suggests. The DTLB miss event is precise and retired, so it is not directly comparable to speculative page-walk cycles without context.

Counter availability is narrow because all events list only counters `0,1`; dense event groups can run into scheduling constraints.

## Test/Build Signals

Useful validation signals include clean JSON parsing, successful pmu-events generation, and `perf list` showing all seven virtual-memory events. On KNL hardware, `perf stat` should schedule page-walk cycle and edge-detect events on counters `0,1`, and `perf record` should accept the PEBS-capable `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` event with its default sample period.
