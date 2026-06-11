# Research: sources/llvm-project/clang/test/SemaCXX/typo-correction-builtin-func.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typo-correction-builtin-func.cpp`
Regression test for typo correction involving builtin function names. `__builtin_isinfinity()` is misspelled and arity-mismatched; Clang should suggest `__builtin_isfinite` but must not emit a misleading “declared here” note, because builtins do not have a normal source declaration. Integration role is diagnostic hygiene for builtin lookup and typo suggestions. Risk is accidentally treating builtin declarations like source declarations in notes or fix-it flows.
