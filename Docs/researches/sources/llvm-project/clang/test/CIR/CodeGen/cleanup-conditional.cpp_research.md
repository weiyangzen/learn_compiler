# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional.cpp`
- Purpose: main non-EH cleanup regression file for ternaries, nested `ExprWithCleanups`, lvalue-result cleanups, lvalue-base spilling across cleanup scopes, and complex-result expressions.
- Important symbols/config: many focused functions including `test_ternary_temporary`, `test_ternary_both_branches`, `test_return_ternary`, `test_false_positive_conditional`, `test_nested_ewc`, `test_lvalue_ternary_cleanup`, `test_lvalue_reload`, `test_complex_cond_cleanup`; structs `S`, `A`, `B`, `T`, `U`, `V`, `R`, `CplxD`.
- Dependencies/integration: CIR exercises `cleanup normal`, conditional flags, `cir.ternary`, `cir.select`, temporary materialization, reference/lvalue handling, and spill/reload of computed lvalue bases. LLVM/OGCG show the concrete CFG and destructor ordering.
- Risks/study notes: this is the richest study file in the subset for full-expression cleanup semantics without EH. `test_lvalue_reload` is especially important because it checks SSA dominance issues when an lvalue address is computed inside a cleanup scope but used after it.
