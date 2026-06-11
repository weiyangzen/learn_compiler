# Research: sources/llvm-project/clang/test/Sema/recover-goto.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/recover-goto.c`
Minimal parser-recovery test for an undeclared label and missing closing brace. It ensures both diagnostics appear and brace matching remains stable after the `goto` error.
