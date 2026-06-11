# Research: sources/llvm-project/clang/test/CodeGen/shared-string-literals.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/shared-string-literals.c`
Purpose: smoke test around emission and possible sharing of identical string literals across globals and a callsite. `globalString`, `globalStringArray`, `anotherGlobalString`, and `printf("123")` force multiple references to `"abc"` and `"123"`. Risk is constant-merging regressions or duplicate literal emission.
