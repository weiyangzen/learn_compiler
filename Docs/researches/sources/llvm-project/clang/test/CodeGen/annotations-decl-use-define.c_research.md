# Research: sources/llvm-project/clang/test/CodeGen/annotations-decl-use-define.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/annotations-decl-use-define.c`
Purpose: same scenario as the previous test, but the later annotated declaration is also the definition. Important symbols/config: `foo`, `xxx`, annotation string `"bar"`, and `@llvm.global.annotations`; integration is declaration merging plus definition-time annotation emission. Risks/study notes: use-before-definition must not suppress global annotation metadata.
