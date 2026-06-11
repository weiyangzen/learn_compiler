# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV81.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV81.td`
Purpose: V81 schedule assembly for the newest architecture visible in this subset. Important symbols are `HexagonV81ItinList`, `HexagonItinerariesV81`, `HexagonModelV81`.

Dependencies/integration: binds `DepScalarItinV81` and `DepHVXItinV81`; V81 is also referenced elsewhere as the threshold for bf16-capable HVX element types. Study note: this file itself remains a thin model wrapper despite V81 feature additions in other components.
