# Research: sources/llvm-project/clang/test/Sema/parentheses.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/parentheses.c`
- Purpose: tests `-Wparentheses` diagnostics and parseable fix-its in C for assignment-in-condition, precedence between bitwise/relational, and ternary precedence.
- Key symbols: `if_assign`, `bitwise_rel`, `conditional_op`; `FileCheck` verifies emitted fix-it ranges.
- Integration/risk/study: diagnostic UX test more than semantic correctness; very brittle to wording and source-range changes.
