# Research: sources/llvm-project/clang/test/Sema/c23-delayed-typo-correction-crashes.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c23-delayed-typo-correction-crashes.c`
Purpose: crash-regression coverage for C23 parsing/typo-correction paths. `GH139913_test` checks that an undeclared macro-like identifier in a variadic call reports undeclared identifiers and expected-expression errors instead of crashing, while `GH137867_test` combines `_Atomic` member misuse with undeclared `atomic_load`. Integration role: defensive parser/Sema stability test. Study note: the value is in surviving bad syntax/lookup combinations, not in subtle standards behavior.
