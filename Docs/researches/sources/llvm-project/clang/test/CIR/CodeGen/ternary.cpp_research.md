# Research: sources/llvm-project/clang/test/CIR/CodeGen/ternary.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ternary.cpp`
Purpose: covers ordinary conditional operator lowering for values, branchy conditions, lvalue results, compound assignment through lvalue conditionals, constant folding, and `void` ternaries. Important symbols are `x`, `foo`, `test_cond_lvalue_assign`, `test_cond_lvalue_ref`, `test_cond_lvalue_compound`, `test_cond_const_*`, and `ternary_void`; CIR uses `cir.select` for simple scalar cases and `cir.ternary` when branch regions or lvalue pointers are required. Dependencies: standard `x86_64` CIR/LLVM/OGCG runs. Integration role: it demonstrates CIR’s split between pure SSA select lowering and region-based conditional lowering that yields pointers or side effects. Risk/study note: phi ordering differs between LLVM and OGCG checks in places, so this file tests semantics plus IR-shape choices.
