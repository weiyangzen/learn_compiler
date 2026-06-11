# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter2/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter2/toy.cpp`
Functionally the same front-end and REPL structure as Chapter1, but now paired with the chapter-local `KaleidoscopeJIT.h` that inserts an optimization transform layer before compilation. Important symbols remain the parser/codegen globals and AST classes, with `HandleTopLevelExpression` using a `ResourceTracker` to execute and then reclaim anonymous-expression code. Dependencies are LLVM IR building APIs plus the local ORC wrapper. Integration role: demonstrates a cleaner separation between language front-end and JIT pipeline while preserving immediate-evaluation behavior. Risks/study notes: same global-state and unchecked-cast caveats as Chapter1; the tutorial emphasis shifts to JIT layering rather than language changes.
