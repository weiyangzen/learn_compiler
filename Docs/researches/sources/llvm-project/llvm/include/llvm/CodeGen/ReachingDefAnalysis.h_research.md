# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ReachingDefAnalysis.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ReachingDefAnalysis.h`
- Purpose: machine analysis tracking the nearest reaching definition of each register/stack object at each instruction.
- Important symbols: `ReachingDef` pointer-tag-compatible wrapper; `MBBReachingDefsInfo`; `ReachingDefInfo` with many query helpers (`getReachingDef`, `getClearance`, `hasSameReachingDef`, move/removal safety queries, global/local use-def collection); new-PM `ReachingDefAnalysis`, printer pass, and legacy wrapper pass.
- Dependencies: loop traversal, machine pass managers, `TinyPtrVector`, `DenseMap`, target register/instruction info.
- Integration role: backend utility analysis for passes like `BreakFalseDeps` and execution-domain reasoning, plus more general motion/removal legality helpers.
- Risks: semantics deliberately differ from classic liveness; relative instruction numbering, loop reprocessing, and live-out markers make the state model subtle.
- Study notes: first distinguish “closest reaching def” from “live value”; then inspect `LiveRegs`/`MBBOutRegsInfos` and the public legality queries built on top.
