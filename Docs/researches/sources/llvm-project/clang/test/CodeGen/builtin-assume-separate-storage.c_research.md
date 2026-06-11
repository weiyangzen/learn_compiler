# Research: sources/llvm-project/clang/test/CodeGen/builtin-assume-separate-storage.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-assume-separate-storage.c`
Purpose: validates `__builtin_assume_separate_storage` lowering to `llvm.assume` with `"separate_storage"` bundles. `test1` checks ordinary use, and `test2` proves arguments are always evaluated, even for `nonconst()`, unlike side-effect-dropping behavior of plain assume. Integration role: exposes alias-separation assumptions to the optimizer with strict operand evaluation semantics. Risk/study note: evaluation behavior is the subtle part here.
