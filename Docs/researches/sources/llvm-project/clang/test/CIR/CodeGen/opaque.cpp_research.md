# Research: sources/llvm-project/clang/test/CIR/CodeGen/opaque.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/opaque.cpp`
Purpose: C++ counterpart for GNU omitted-middle conditional (`a ?: b`) across scalar, complex, lvalue, compound-assignment, and pointer-lvalue cases.  
Important symbols/configuration: `foo`, `foo2`, `foo3`, `test_gnu_binary_lvalue_assign`, `...compound`, `...ptr`; CIR uses `cir.ternary` both for values and for lvalue pointer selection.  
Dependencies/integration role: protects CIR’s expression-category handling under opaque-pointer lowering, especially when the conditional must yield an addressable location rather than a plain value.  
Risks/study notes: lvalue-preserving GNU semantics are the interesting part; the pointer-returning ternary in assignment/compound cases is easy to break if CIR collapses everything to rvalues too early.
