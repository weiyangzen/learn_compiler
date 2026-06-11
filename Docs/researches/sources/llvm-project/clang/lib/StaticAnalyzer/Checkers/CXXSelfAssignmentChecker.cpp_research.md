# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXSelfAssignmentChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CXXSelfAssignmentChecker.cpp`
- Purpose: force analysis of copy/move assignment operators along both self-assignment and non-self-assignment paths.
- Important symbols/config: `CXXSelfAssignmentChecker` uses `check::BeginFunction`; in assignment operators it binds parameter 0 either to `this` or to its original value, then emits two transitions tagged with explanatory notes.
- Dependencies: `CXXMethodDecl` classification (`isCopyAssignmentOperator`, `isMoveAssignmentOperator`), `ProgramStateRef::bindLoc`, and note-tag support in `CheckerContext`.
- Integration role: this checker does not diagnose directly. It is a path-splitting enabler so other checkers can detect issues that only appear under aliasing with `*this`.
- Risks: only top-frame methods are considered, so inlined/operator wrapper scenarios are ignored. It assumes the first parameter is the assignment source, which is correct for canonical assignment operators but keeps the checker narrow by design.
- Study notes: this is a pure analysis-scheduler checker; useful to remember when investigating why assignment operators get duplicated paths in reports.
