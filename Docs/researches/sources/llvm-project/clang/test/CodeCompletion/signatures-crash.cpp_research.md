# Research: sources/llvm-project/clang/test/CodeCompletion/signatures-crash.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/signatures-crash.cpp`
Purpose: ensure overload-signature completion on member calls does not crash for normal member access or explicit pr-values. Key symbols are `map::find(int)` and `map::find()` with checks for `OVERLOAD: [#void#]find(<#int#>)`; dependency is cc1 code-completion formatting; study point is completion location sensitivity on `m->find` vs `(m+0)->find`.
