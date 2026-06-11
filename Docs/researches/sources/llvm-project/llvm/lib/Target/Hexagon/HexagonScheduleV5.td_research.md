# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV5.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV5.td`
Purpose: V5-specific scheduling model with basic pseudo itineraries and two explicit load/store classes for slot0/1. Important symbols are `HexagonV5PseudoItin`, `HexagonV5ItinList`, `HexagonItinerariesV5`, and `HexagonModelV5` with `IssueWidth = 4`, `LoadLatency = 1`, `CompleteModel = 0`.

Dependencies/integration: composes `DepScalarItinV5` with pseudo entries and exposes a `ProcessorItineraries` object used by the subtarget. Study note: this is a minimal scalar-era model, without HVX resources.
