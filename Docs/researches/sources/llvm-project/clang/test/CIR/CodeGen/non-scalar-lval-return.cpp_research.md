# Research: sources/llvm-project/clang/test/CIR/CodeGen/non-scalar-lval-return.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/non-scalar-lval-return.cpp`
Purpose: verifies member access on a returned aggregate temporary (`getStruct(0).member`) is lowered by materializing the aggregate result before lvalue projection.  
Important symbols/configuration: `Struct`, `getStruct`, `use`; CIR uses a temporary alloca, stores the returned record, then `cir.get_member` and `cir.load`.  
Dependencies/integration role: exercises expression lowering where an rvalue record must become an addressable temporary for subobject access.  
Risks/study notes: CIR→LLVM and OGCG differ because OGCG scalarizes the small return; the test mainly protects CIR’s temporary-materialization strategy.
