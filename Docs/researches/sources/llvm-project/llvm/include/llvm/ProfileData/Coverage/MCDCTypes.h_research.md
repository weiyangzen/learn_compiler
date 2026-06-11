# Research: sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/MCDCTypes.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/MCDCTypes.h`

- Purpose: defines the compact type system for MC/DC-specific metadata attached to coverage regions.
- Important symbols/config:
  - `ConditionID`, `ConditionIDs`.
  - `DecisionParameters`: `BitmapIdx`, `NumConditions`.
  - `BranchParameters`: condition `ID` and `{FalseID, TrueID}` relation set.
  - `Parameters`: `std::variant<std::monostate, DecisionParameters, BranchParameters>`.
  - Helper `getParams<...>()` for checked extraction from the variant.
- Dependencies: only standard type traits/variant and LLVM data type support.
- Integration role: shared payload type used by `CounterMappingRegion` for MC/DC decision and branch regions.
- Risks: the API relies on assertions rather than recoverable errors when extracting the wrong variant alternative.
- Study notes: this is purely a schema/header layer; the actual MC/DC algorithms live in `CoverageMapping.h`.
