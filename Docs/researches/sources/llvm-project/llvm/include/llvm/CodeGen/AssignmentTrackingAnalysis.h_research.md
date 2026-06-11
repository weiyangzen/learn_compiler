# Research: sources/llvm-project/llvm/include/llvm/CodeGen/AssignmentTrackingAnalysis.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/AssignmentTrackingAnalysis.h`
- Purpose: analysis results and pass declarations for debug assignment tracking variable-location reconstruction.
- Important symbols: `VariableID`, `VarLocInfo`, `FunctionVarLocs` with single-location and per-instruction spans, `DebugAssignmentTrackingAnalysis`, printer pass, legacy `AssignmentTrackingAnalysis`.
- Dependencies/integration: uses debug metadata, `RawLocationWrapper`, `DebugVariable`, pass-manager and legacy-pass APIs.
- Risks/study notes: `FunctionVarLocs` is effectively read-only after builder initialization; variable-location ranges are stored as index spans into one flat vector, so iterator stability and builder correctness matter.
