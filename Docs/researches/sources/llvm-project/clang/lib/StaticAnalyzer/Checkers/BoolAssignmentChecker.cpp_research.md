# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BoolAssignmentChecker.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BoolAssignmentChecker.cpp`
- Purpose: warns when non-Boolean integer values are assigned into Boolean-typed storage.
- Important symbols/configuration: `isBooleanType()` accepts C++/C99 `bool` plus typedef spellings `BOOL`, `_Bool`, `Boolean`; `checkBind()` constrains assigned nonloc values to `[0,1]` and reports violations or tainted possibilities.
- Dependencies: analyzer bind callback, taint utilities, bug reporting, constraint manager.
- Integration role: cheap semantic sanity checker during stores/binds.
- Risks: only reasons about `NonLoc` values written into `TypedValueRegion`s; non-integer/unknown/undef cases are delegated elsewhere.
- Study notes: tainted values that may be outside `[0,1]` produce a softer “might assign a tainted non-Boolean value” report.
