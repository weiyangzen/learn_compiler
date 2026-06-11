# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/Lifetimebound.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Lifetimebound.h`
- Purpose: fixture for `[[clang::lifetimebound]]` application via APINotes and source attributes.
- Important symbols: `funcToAnnotate`, `MyClass::annotateThis`, `annotateThis2` (already annotated), `methodToAnnotate`.
- Dependencies/integration: included by `lifetimebound.cpp`.
- Risks/study notes: this file supports comparison of source-declared vs APINotes-injected lifetimebound on both parameters and implicit `this`.
