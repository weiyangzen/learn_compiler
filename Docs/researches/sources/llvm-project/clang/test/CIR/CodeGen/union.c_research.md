# Research: sources/llvm-project/clang/test/CIR/CodeGen/union.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/union.c`
Purpose: validates CIR representation and access lowering for C unions, including incomplete unions, packed/padded layout, scalar member access, and array member access.

Important symbols/configuration: unions `U1`..`U4`, incomplete `IncompleteU`, global `p`, and functions `f1`, `f2`, `shouldGenerateUnionAccess`, `f3`, `f5`. CIR record forms encode `packed`/`padded`; member access uses `cir.get_member`, array indexing uses `cir.get_element`.

Dependencies/integration: this is a layout-plus-access test. LLVM/OGCG reduce unions to storage types of max size/alignment (`i32`, `double`, packed `{ i32, i8 }`, padded `{ i32, [4 x i8] }`) and often treat accesses as direct stores/loads at the same base address.

Risks/study notes: useful for understanding how CIR preserves all union members in type metadata even when LLVM storage collapses to one physical layout. Packed vs padded unions are the critical ABI-sensitive cases.
