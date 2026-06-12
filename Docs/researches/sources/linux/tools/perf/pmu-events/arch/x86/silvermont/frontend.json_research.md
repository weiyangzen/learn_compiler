# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/frontend.json

## Purpose

This JSON file defines Silvermont frontend PMU aliases for perf. It contains eight events for branch-address-calculator clears, decode restrictions from wrong predecode length prediction, instruction-cache accesses and outcomes, and microcode sequencer entry.

## Important APIs/Data Structures

The file is a JSON array of event objects. Every entry includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

Important families are `BACLEARS` with `ALL`, `COND`, and `RETURN` variants; `ICACHE` with `ACCESSES`, `HIT`, and `MISSES`; `DECODE_RESTRICTION.PREDECODE_WRONG`; and `MS_DECODED.MS_ENTRY`. All entries target counters `0,1` with `SampleAfterValue: "200003"`.

## Control Flow

The file is declarative. Perf's pmu-events generator reads each object and produces core PMU aliases for Silvermont. At runtime, selecting an alias programs the listed event code and unit mask on a generic counter.

The suffixes select frontend subconditions: branch resteers by branch type, instruction-cache hit/miss/access classification, a predecode restriction condition, or entry into MSROM-delivered microcode flows.

## Dependencies

The table depends on Silvermont core PMU encodings for event codes `0xE6`, `0xE9`, `0x80`, and `0xE7`. It also depends on the Silvermont directory mapping to provide the PMU unit context, since these entries do not include a `Unit` field.

## Integration Points

These events integrate with Silvermont frontend and pipeline analysis. `BACLEARS` events connect branch prediction recovery to retired branch events in `pipeline.json`; `ICACHE` events explain fetch supply problems; and `MS_DECODED.MS_ENTRY` helps identify instructions, faults, traps, or assists that require microcode ROM flows.

## Risks

The `BACLEARS` variants are closely related but not interchangeable; conditional and return clears should not be treated as all clears. `ICACHE.MISSES` counts instruction fetch misses or memory requests rather than cycles, while fetch-stall events in other files count stalled cycles. Confusing counts with cycles can produce incorrect frontend bottleneck conclusions.

## Test/Build Signals

The file parses as valid JSON and contains eight entries. Build checks should verify the expected families `BACLEARS`, `ICACHE`, `DECODE_RESTRICTION`, and `MS_DECODED`. Runtime smoke tests should confirm `perf list` exposes aliases such as `BACLEARS.ALL`, `ICACHE.MISSES`, and `MS_DECODED.MS_ENTRY` on Silvermont.
