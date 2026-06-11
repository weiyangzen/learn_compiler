# Research: sources/llvm-project/clang/test/Sema/ast-print-x86.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/ast-print-x86.c`
Purpose: checks AST pretty-printing of x86 inline asm preserves normalized spelling and operand formatting. Important symbol is `assembly()` with one `__asm__ __volatile__` statement and `FileCheck` expectation. Dependencies are `-ast-print` and x86 registered target support. Integration role: protects source round-tripping / pretty-printer output for backend-relevant inline asm syntax. Risk/study note: this is formatting-oriented, not semantic coverage.
