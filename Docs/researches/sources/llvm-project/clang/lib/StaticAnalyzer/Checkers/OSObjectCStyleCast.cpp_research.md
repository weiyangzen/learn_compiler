# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/OSObjectCStyleCast.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/OSObjectCStyleCast.cpp`
- Purpose: AST checker for C-style casts of `OSObject`-derived pointers, warning that they are type-confusion-prone and should use kernel casting helpers.
- Important symbols: custom matcher `mentionsBoundType`, `emitDiagnostics()`, and `checkASTCodeBody()` with matchers for `(Foo *)expr` where both source and target are `OSMetaClassBase`/`OSObject`-related.
- Integration role: AST-only security checker; exempts known safer patterns like `safeMetaCast` and `allocClassWithName("Foo")` when the string matches the cast target type.
- Risks: heavily name-based and specialized to XNU conventions; the string/type matching escape hatch is narrow and may miss equivalent safe wrappers.
- Study notes: `hasTypePointingTo(...)` is a useful local helper for composing pointer-to-record matchers cleanly.
