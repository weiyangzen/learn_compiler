# Research: sources/llvm-project/clang/test/CodeGen/builtin-assume-dereferenceable.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-assume-dereferenceable.c`
Purpose: checks lowering of `__builtin_assume_dereferenceable` to `llvm.assume` with `"dereferenceable"` operand bundles. `test1`..`test5` cover constant sizes and several integer/float source types for the byte count. Integration role: gives the optimizer dereferenceability facts derived from source builtins. Risk/study note: non-integer counts are explicitly converted (`fptoui` for float), so type-conversion behavior is part of the contract.
