# Research: sources/llvm-project/clang/test/CodeGen/builtin-align.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-align.c`
Purpose: comprehensive lowering test for `__builtin_is_aligned`, `align_up`, and `align_down` over pointer and integer-like source types. The `TYPE` macro selects `void*`, `float*`, `long`, or `unsigned short`, and checks cover constant initializers plus per-type masking/truncation logic, including pointer lowering via `llvm.ptrmask`. Integration role: defines the generic lowering scheme for these builtins and how alignment operands widen or truncate. Risk/study note: the `unsigned short` mode is specifically guarding against incorrect zext instead of trunc.
