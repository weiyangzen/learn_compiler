# Research: sources/llvm-project/clang/test/CodeGen/asm-label-inline-builtins.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm-label-inline-builtins.c`
Purpose: verifies that clang-generated `.inline` helper names stay consistent when the original declaration uses asm labels. Important symbols are `vprintf`, `__vfprintf_chk`, `__vprintf_chk`, and test function `test`; the IR should call `@__vprintfieee128.inline` and that helper should call `@__vfprintf_chkieee128`. Integration role is GNU inline emission plus asm-label name mapping; risk is mismatched caller/callee symbol names for synthesized inline bodies.
