# Research: sources/llvm-project/clang/test/CodeGen/attr-alwaysinline.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-alwaysinline.cpp`
Purpose: checks statement attribute `[[clang::always_inline]]` on calls/expressions/loops causes IR call sites to carry `alwaysinline`, while `[[gnu::always_inline]]` in the shown contexts does not. Important symbols are `foo`, `func`, `bar`, `f`, `g`, and `operator==`. Integration role is statement-attribute lowering to call-site attributes; risk is attaching the attribute too broadly or not propagating it through nested expression forms.
