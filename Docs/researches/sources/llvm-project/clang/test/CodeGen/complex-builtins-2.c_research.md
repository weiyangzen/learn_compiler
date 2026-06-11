# Research: sources/llvm-project/clang/test/CodeGen/complex-builtins-2.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-builtins-2.c`
- Purpose: tests optimized lowering of complex conjugation builtins.
- Important symbols/configuration: `test__builtin_conjf`, `test__builtin_conj`, `test__builtin_conjl`.
- Dependencies/integration: checks each builtin becomes a sign flip (`fneg`) of the imaginary component in IR.
- Risks/study notes: tight canonicalization test showing these builtins do not need library calls.
