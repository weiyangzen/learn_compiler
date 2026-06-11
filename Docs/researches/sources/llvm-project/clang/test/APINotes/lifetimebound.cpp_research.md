# Research: sources/llvm-project/clang/test/APINotes/lifetimebound.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/lifetimebound.cpp`
- Purpose: validates lifetimebound notes on parameters and methods, plus preservation of source-authored lifetimebound.
- Important symbols/config: AST dump filters for `funcToAnnotate`, `annotateThis`, `methodToAnnotate`; `CHECK` looks for `LifetimeBoundAttr` on parameter or method type.
- Dependencies/integration: includes `Lifetimebound.h`.
- Risks/study notes: the `annotateThis2` case ensures APINotes do not need to duplicate an already-present attribute.
