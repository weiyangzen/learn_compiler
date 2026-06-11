# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/CommonBugCategories.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/CommonBugCategories.h`
- Purpose: Declares common category strings for analyzer diagnostics.
- Important symbols/configuration: extern `const char *const` names such as `AppleAPIMisuse`, `CoreFoundationObjectiveC`, `LogicError`, `MemoryRefCount`, `MemoryError`, `UnixAPI`, `CXXObjectLifecycle`, `CXXMoveSemantics`, `SecurityError`, `UnusedCode`, `TaintedData`.
- Dependencies: None beyond namespace structure.
- Integration role: Shared constants used by `BugType` creators to keep category labels consistent across checkers and reports.
- Risks: Pure declarations; correctness depends on matching definitions elsewhere. Renaming categories changes user-visible output and possibly suppression matching.
- Study notes: This header is low-level but important for taxonomy consistency in emitted diagnostics.
