# Research: sources/llvm-project/clang/test/CodeGen/fp-contract-fast-pragma.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-contract-fast-pragma.cpp`
Purpose: tests `#pragma clang fp contract(fast/off)` and template/file-scope propagation, both in normal and strict-FP modes. Functions `fp_contract_1`-`fp_contract_8`, `template_muladd`, and template class `fp_contract_4` cover statement scope, template instantiation, builtin sqrt, and pragma stacking; study note is this is one of the richer contraction-state propagation tests.
