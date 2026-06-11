# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegacyLegalizerInfo.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegacyLegalizerInfo.h`
- Purpose: deprecated-but-still-used legality description framework for GlobalISel operations.
- Important symbols/configuration: `LegacyLegalizeActions::LegacyLegalizeAction` enum; `InstrAspect`; `LegacyLegalizeActionStep`; `LegacyLegalizerInfo` stores per-opcode/type legality tables and size-change strategies for scalars, vector elements, pointer address spaces, and vector element counts.
- Dependencies: uses `LLT`, `TargetOpcode`, `DenseMap`, `unordered_map`, `std::function`, and `LegalityQuery`.
- Integration role: target-side policy object that answers “what legalization step should happen next?” for old-style GlobalISel legalization flows.
- Risks: callers must invoke `computeTables()` after populating rules; otherwise queries may be wrong. The design is complex and stateful, with separate temporary specification structures and derived query tables.
- Study notes: the helper strategy functions (`widenToLargerTypesAndNarrowToLargest`, `moreToWiderTypesAndLessToWidest`, etc.) encode common legalization policies; the comments around `SizeAndActionsVec` are the best guide to the table model.
