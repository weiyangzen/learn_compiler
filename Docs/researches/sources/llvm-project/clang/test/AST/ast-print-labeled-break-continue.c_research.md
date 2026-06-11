# Research: sources/llvm-project/clang/test/AST/ast-print-labeled-break-continue.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-labeled-break-continue.c`
Purpose: verifies printer support for C2y labeled `break` and `continue`. Important symbols are labels `a` and `c` inside nested `while`/`for` loops in `TestLabeledBreakContinue()`, and the check is mostly about indentation and label placement. Integration role: regression coverage for very new control-flow syntax.
