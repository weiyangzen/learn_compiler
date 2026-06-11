# Research: sources/llvm-project/clang/test/CodeGen/attr-no-tail.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-no-tail.c`
Purpose: checks that `not_tail_called` becomes `notail` on eligible direct calls, but not on indirect calls or calls to unattributed functions. Key symbols are `callee0`, `callee1`, `callee2`, `FuncTy`, and `foo0`. Integration is call-site lowering rather than callee attribute emission; study note is to compare the direct and indirect `callee1` cases.
