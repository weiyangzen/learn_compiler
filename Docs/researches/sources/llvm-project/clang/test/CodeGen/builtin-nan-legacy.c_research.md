# Research: sources/llvm-project/clang/test/CodeGen/builtin-nan-legacy.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-nan-legacy.c`
MIPS legacy-NaN mode regression (`-mnan=legacy`) for `__builtin_nan` and `__builtin_nans`. Its main value is documenting the legacy quiet-bit inversion corner case during float truncation, so the test acts as a lock on current APFloat/Clang interaction rather than ideal IEEE semantics.
