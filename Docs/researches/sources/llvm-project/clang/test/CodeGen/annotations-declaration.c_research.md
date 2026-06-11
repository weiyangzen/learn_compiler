# Research: sources/llvm-project/clang/test/CodeGen/annotations-declaration.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-declaration.c`
Purpose: checks that annotations on a declaration-only function still produce global annotation metadata. Important symbols/config: annotated `int foo();`, `main`, and `@llvm.global.annotations`; integration is attribute serialization even without a visible definition. Risks/study notes: declaration-only cases are often omitted accidentally when annotation emission is tied to definitions.
