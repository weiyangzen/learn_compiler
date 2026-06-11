# Research: sources/llvm-project/clang/test/CodeGen/builtin-nanf.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-nanf.c`
Constant-folding test for `__builtin_nanf` payload parsing on Darwin. The array `n[]` exercises empty, decimal, and hex payload spellings and uses `grep` on emitted IR to pin exact float NaN payload materialization; study note: this is payload parser coverage, not runtime math behavior.
