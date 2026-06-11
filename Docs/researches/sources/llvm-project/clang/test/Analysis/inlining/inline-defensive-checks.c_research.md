# Research: sources/llvm-project/clang/test/Analysis/inlining/inline-defensive-checks.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/inline-defensive-checks.c`
Purpose: tests `suppress-inlined-defensive-checks=true`, which should propagate facts from trivial defensive checks across inlined boundaries and related expressions. Important symbols are `idc`, `idcZero`, the many `testNN` functions, symbolic-region cases, pointer-offset/unary-operator cases, and divide-by-zero analogues. Dependencies are the core checker with that analyzer config enabled. Risks/study notes: comments mark known false negatives and missing symbolic-region propagation, so this is both policy coverage and a map of current limitations.
