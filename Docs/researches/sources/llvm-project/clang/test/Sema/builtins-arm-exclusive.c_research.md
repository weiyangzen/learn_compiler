# Research: sources/llvm-project/clang/test/Sema/builtins-arm-exclusive.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive.c`
Purpose: broad Armv7-A semantic validation for exclusive/acquire-release builtins and `clrex`. Important symbols are `test_ldrex`, `test_strex`, `test_ldrexd`, `test_strexd`, `test_ldaex`, `test_stlex`, plus `struct Simple`; they cover valid scalar/pointer cases, wrong aggregate usage, qualifier drops, arity errors, and 8-byte-only constraints for the `*xd` variants. Dependencies/config: `-triple armv7`, Clang’s `-verify` annotations, and ARM builtin typing rules. Risk/study note: this file mixes feature checks with detailed argument typing, so it is a good map of which diagnostics come from target size rules versus generic atomic-builtin pointer validation.
