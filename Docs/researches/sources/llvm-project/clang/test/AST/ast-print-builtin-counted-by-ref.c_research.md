# Research: sources/llvm-project/clang/test/AST/ast-print-builtin-counted-by-ref.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-builtin-counted-by-ref.c`
Purpose: verifies AST-print support for the Linux-oriented `__builtin_counted_by_ref` builtin and `counted_by` flexible-array attribute. Important symbols are `fam_struct`, `array[] __attribute__((counted_by(count)))`, and `test1`, whose `_Generic` expression should print with the builtin intact. This is ABI/layout adjacent because `counted_by` annotates flexible array metadata.
