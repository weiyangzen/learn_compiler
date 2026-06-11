# Research: sources/llvm-project/clang/test/CodeGen/fp-reciprocal-pragma.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-reciprocal-pragma.cpp`
Purpose: equivalent coverage for `#pragma clang fp reciprocal(on|off)`, including interaction with `-freciprocal-math` and `reassociate(on)`. Key symbols are `base`, `fp_recip_simple`, `fp_recip_disable`, `template_recip`, `fp_file_scope_on/stop`, and `fp_recip_many`; checks look for the `arcp` fast-math flag on `fdiv` or transformed sequences. Dependencies are O3 optimization, pragma state management, and fast-math flag combination rules. Integration role is guarding reciprocal-approximation enable/disable semantics; risk is scope leakage or miscombining `arcp` with `reassoc`.
