# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaggedUnionModeling.h

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaggedUnionModeling.h`
- Purpose: shared helpers for tagged-union-like modeling, specifically documented as backing `StdVariantChecker.cpp`.
- Important symbols/configuration: predicates like `isCopyConstructorCall`, `isMoveAssignmentCall`, `isStdVariant`, plus templates `removeInformationStoredForDeadInstances` and `handleConstructorAndAssignment`.
- Dependencies: `ProgramState`, `CallEvent`, `CheckerContext`, `MemRegion`, and a caller-supplied `TypeMap` program-state trait.
- Integration role: provides reusable state-transfer logic for copy/move/value construction and region invalidation cleanup.
- Risks: value-constructor path assumes the active alternative can be derived from `ArgSVal.getType(...).getPointeeType()`, so callers must ensure the representation matches that expectation. System-header calls are skipped during invalidation cleanup.
- Study notes: this is infrastructure, not a checker; actual diagnostics and type-map definitions live elsewhere.
