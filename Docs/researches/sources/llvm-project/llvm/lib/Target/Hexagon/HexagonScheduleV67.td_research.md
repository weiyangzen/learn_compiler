# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67.td`
Purpose: V67 schedule assembly. Important symbols are `HexagonV67ItinList`, `HexagonItinerariesV67`, and `HexagonModelV67`.

Dependencies/integration: notably reuses `DepScalarItinV66` and `DepHVXItinV66` rather than V67-specific dependency lists. Risks/study notes: that reuse is either intentional compatibility or a maintenance trap, so V67 timing changes would need auditing here first.
