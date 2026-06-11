# Research: sources/llvm-project/clang/test/FixIt/fixit-missing-type-spec.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-missing-type-spec.c`
Purpose: tests insertion of implicit `int` in old C modes and diagnostic differences in C90/C99/C23. Symbols/config: top-level and local declarations, attributes, `f2(void)`; multiple `verify` prefixes. Deps/integration: parser + standard-mode diagnostics + `cat %t | FileCheck`. Risks/study: C23 turns historical fix-it cases into hard errors, so behavior is intentionally mode-sensitive.
