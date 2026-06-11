# Research: sources/llvm-project/clang/test/CodeGen/ffp-contract-fhp-pragma-override.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-fhp-pragma-override.cpp`
Purpose: tests how local and file-scope `#pragma STDC FP_CONTRACT` / `#pragma clang fp contract(...)` override `-ffp-contract=fast-honor-pragmas`. Many `fp_contract_*` functions cover `on/off/default/fast`; risk is pragma state leakage across scopes or wrong lowering choice between plain ops, `contract` ops, and `llvm.fmuladd`.
