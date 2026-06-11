# Research: sources/llvm-project/clang/test/AST/ast-print-no-sanitize.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-no-sanitize.cpp`
Purpose: verifies normalization of `no_sanitize_memory` spellings in AST print. Important symbols are `should_not_crash_1` and `should_not_crash_2`, expected to print as GNU/C++11 attribute spellings of `no_sanitize("memory")`. Integration role: tiny printer regression preventing crashes and ensuring consistent attribute canonicalization.
