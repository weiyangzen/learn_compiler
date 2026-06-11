# Research: sources/llvm-project/clang/test/CodeGen/fp-contract-pragma.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-contract-pragma.cpp`
Purpose: same contract behavior coverage, but for standard `#pragma STDC FP_CONTRACT`. Key coverage expands beyond the previous file with `fp_contract_8..15`, checking how subtraction/negation canonicalize into `llvm.fmuladd` or intentionally stay as `fmul` plus `fsub`, so this file exercises both pragma semantics and expression normalization. Dependencies are C++ codegen, standard FP pragmas, and LLVM IR pattern matching under `-O3`. Risks/study notes: this is a dense catalog of corner cases where equivalent source forms should or should not fuse; assignments to temporaries (`fp_contract_14/15`) are the visible “do not contract” boundaries.
