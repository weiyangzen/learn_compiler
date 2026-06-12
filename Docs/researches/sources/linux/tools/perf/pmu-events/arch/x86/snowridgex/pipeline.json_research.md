# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/pipeline.json

## Purpose

This file defines Snow Ridge X pipeline-oriented perf PMU event metadata. It contains 60 JSON event records for retired branches, branch mispredictions, BTB clears, unhalted cycles, divider busy cycles, retired instructions, load blocks, machine clears, topdown analysis slots, issued uops, and retired uop classes.

The table provides the symbolic event names and hardware selector metadata that perf needs for pipeline and topdown performance analysis on this x86 CPU family.

## Important APIs/Data Structures

The top-level structure is a JSON array of event descriptors. Common fields are:

- `EventName`: user-visible event alias.
- `BriefDescription`: concise event summary.
- `PublicDescription`: extended event documentation where present.
- `EventCode`: raw event select value for programmable events.
- `UMask`: unit mask for many subevents.
- `Counter`: counter eligibility; most use `0,1,2,3`, while fixed events identify fixed counters.
- `SampleAfterValue`: default sampling period.
- `PEBS`: set to `1` for precise-event-capable records.
- `Deprecated`: marks three legacy records.

The file includes 26 PEBS-capable records and three fixed-counter aliases: `CPU_CLK_UNHALTED.CORE`, `CPU_CLK_UNHALTED.REF_TSC`, and `INST_RETIRED.ANY`. The three deprecated records are `CYCLES_DIV_BUSY.ANY`, `MACHINE_CLEARS.ANY`, and `MACHINE_CLEARS.PAGE_FAULT`.

Event-name families include branch retirement (`BR_INST_RETIRED.*`), branch misprediction retirement (`BR_MISP_RETIRED.*`), `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `LD_BLOCKS.*`, `MACHINE_CLEARS.*`, `TOPDOWN_*`, and uop accounting (`UOPS_ISSUED.*`, `UOPS_RETIRED.*`).

## Control Flow

This file is declarative and has no executable control flow. The implied perf flow is:

1. Load Snow Ridge X pipeline event descriptors.
2. Match a user-selected `EventName`.
3. Determine whether the event maps to a fixed counter or a programmable counter.
4. Program `EventCode`, `UMask`, counter constraints, sample period, and precise-event capability as appropriate.
5. Preserve deprecation metadata for old aliases while presenting active replacements where descriptions indicate them.

Topdown records represent categorized pipeline slots such as bad speculation, back-end bound, front-end bound, and retiring. They are still encoded as event descriptors in this file rather than as formulas.

## Dependencies

The file depends on perf's pmu-events JSON schema and x86 PMU support for programmable counters, fixed counters, PEBS, and topdown slots. It also depends on Snow Ridge X hardware definitions for branch events (`0xc4` and `0xc5`), cycle events (`0x3c`), instruction retirement (`0xc0` or fixed counter 0), load-block events (`0x03`), machine-clears events, and uop/topdown encodings.

Fixed-counter records depend on perf understanding `Counter` strings such as `Fixed counter 0`, `Fixed counter 1`, and `Fixed counter 2`. Programmable aliases such as `CPU_CLK_UNHALTED.CORE_P`, `CPU_CLK_UNHALTED.REF_TSC_P`, and `INST_RETIRED.ANY_P` depend on general-purpose counters instead.

## Integration Points

The branch and misprediction records integrate with branch behavior analysis and are marked PEBS-capable where applicable. The cycle and instruction records integrate with baseline metrics such as IPC, frequency-sensitive cycle counts, and reference-cycle comparisons.

The `LD_BLOCKS.*` and `MACHINE_CLEARS.*` groups integrate with memory-ordering and speculation investigations, while `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, and `TOPDOWN_RETIRING.ALL` integrate with topdown-style bottleneck classification. Uop records integrate with issue and retirement accounting, including specific classes such as `UOPS_RETIRED.IDIV`, `UOPS_RETIRED.MS`, and `UOPS_RETIRED.X87`.

## Risks

Fixed-counter and programmable-counter aliases have similar descriptions but different `Counter` and `EventCode` shapes. Tooling that assumes every event has an `EventCode` would mishandle fixed-counter records. Conversely, tooling that ignores the `_P` variants would miss programmable-counter alternatives.

PEBS support is uneven and explicitly flagged; assuming all pipeline events are precise would be incorrect. Deprecated records remain in the table for compatibility and should not be promoted as primary names. Topdown events are encoded as plain descriptors here, so downstream tooling must know how these event names relate to any higher-level topdown metric presentation.

## Test/Build Signals

Validation should confirm the JSON parses, contains 60 records, and preserves the expected schema variation: 26 records with `PEBS: "1"`, three fixed-counter records, and three deprecated records. Parser tests should cover fixed-counter events without `EventCode`, programmable equivalents with `EventCode`, PEBS branch events, and topdown event names.

Build signals include successful pmu-events generation and `perf list` availability for representative events such as `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.TAKEN_JCC`, `CPU_CLK_UNHALTED.REF_TSC`, `INST_RETIRED.ANY_P`, `LD_BLOCKS.STORE_FORWARD`, and `TOPDOWN_BE_BOUND.MEM_SCHEDULER`.
