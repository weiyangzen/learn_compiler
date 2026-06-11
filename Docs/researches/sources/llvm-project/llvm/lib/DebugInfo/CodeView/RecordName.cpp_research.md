# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/RecordName.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/RecordName.cpp`
- Purpose: computes human-readable names for CodeView type records and extracts symbol names from serialized symbol records.
- Important symbols: `TypeNameComputer` is a `TypeVisitorCallbacks` implementation that synthesizes names for selected type kinds (`ArgList`, `StringList`, class/enum/union names, procedures, member functions, pointers, modifiers, etc.); `computeTypeName` runs the visitor and falls back to `"<unknown UDT>"` on failure. `getSymbolNameOffset` hardcodes name-field byte offsets for many `SymbolKind`s; `getSymbolName` uses those offsets, except `S_CONSTANT`, which requires full deserialization because of variable-length `APSInt`.
- Dependencies / integration / risks: depends heavily on stable record layout knowledge plus `visitTypeRecord`, `TypeCollection`, and `SymbolRecordMapping`. Many type kinds intentionally produce empty names, so callers must tolerate unknowns. The hardcoded symbol offsets are brittle if record layouts evolve.
