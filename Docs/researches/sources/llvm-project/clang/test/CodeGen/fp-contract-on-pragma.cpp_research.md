# Research: sources/llvm-project/clang/test/CodeGen/fp-contract-on-pragma.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-contract-on-pragma.cpp`
Purpose: C++ IR regression test for `#pragma clang fp contract(on|off)` and its scoping rules. Important symbols are `fp_contract_1..7`, `template_muladd`, and `fp_contract_4<T>::method`, with `FileCheck` expecting either `@llvm.fmuladd` or separate `fmul`/`fadd` sequences under `%clang_cc1 -O3 -emit-llvm`. Dependencies are Clang pragma parsing, template instantiation, and LLVM fused-multiply-add lowering on the Itanium ABI triple. Integration role is guarding pragma state propagation across blocks, file scope, and templates; main risks are state leakage after compound scopes and incorrect fusion when the multiply result has multiple uses (`fp_contract_7`, PR25719).
