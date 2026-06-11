# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfpmadb.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vfpmadb.c`
Purpose: overloaded CodeGen test for `__riscv_nds_vfpmadb` across plain, masked, RM, and RM+masked signatures. Important symbols/config: backend calls remain `@llvm.riscv.nds.vfpmadb` / `.mask`, scalar operand stays `float`, default RM is `7`, explicit `RNE` is `0`, and masked non-policy lowering uses policy immediate `3`. Dependencies/integration: checks overload dispatch by argument count and first-argument mask presence, then exact LLVM lowering. Risks/study notes: because several overload families coexist, wrong overload ranking would surface as swapped operand order or missing RM/policy operands.
