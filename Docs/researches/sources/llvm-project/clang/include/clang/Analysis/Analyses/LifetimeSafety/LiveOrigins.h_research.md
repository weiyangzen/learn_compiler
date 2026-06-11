# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LiveOrigins.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LiveOrigins.h`
- Purpose: backward dataflow analysis computing which origins are live at each program point and why.
- Important symbols:
  - `CausingFactType` = `PointerUnion<const UseFact*, const OriginEscapesFact*>`.
  - `LivenessKind` (`Dead`, `Maybe`, `Must`) and `LivenessInfo` storing cause + certainty.
  - `LivenessMap = ImmutableMap<OriginID, LivenessInfo>`.
  - `LiveOriginsAnalysis` with `getLiveOriginsAt(ProgramPoint)` and `dump(...)`.
- Dependencies: `Facts`, `Origins`, CFG, `AnalysisDeclContext`, LLVM immutable maps/folding sets/debug.
- Integration role: provides the “is any future use/escape still interested in this origin?” signal required to decide whether an expired loan actually matters.
- Risks / subtle points:
  - `Maybe` vs `Must` encodes path sensitivity into diagnostic confidence; later consumers must preserve that distinction.
  - Causes collapse to the earliest use when multiple paths contribute, so precision is intentionally lossy for diagnostics.
- Study notes: this is the backward half of the pipeline; read alongside `LoanPropagation` to see how liveness and loan possession are intersected.
