# Research: sources/llvm-project/clang/test/CIR/CodeGen/binassign.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/binassign.c`
- Purpose: regression coverage for simple assignment lowering in C23 across three pipelines: CIR text (`-emit-cir`), CIR-to-LLVM (`-emit-llvm -fclangir`), and legacy Clang LLVM (`OGCG`).
- Important symbols/config: `binary_assign`, `binary_assign_struct`, `ignore_result_assign`; globals `gs`, `gsv`; `struct S` vs `struct SV` checks `cir.copy` and volatile memcpy behavior. `-Wno-unused-value` is needed for discarded assignment expressions.
- Dependencies/integration: depends on CIR ops such as `cir.alloca`, `cir.store`, `cir.copy`, `cir.cast ptr_to_bool`, `cir.if`, and LLVM lowering to `alloca`, `store`, `llvm.memcpy`, `icmp`. This is a direct CodeGen contract test for scalar, aggregate, volatile, array-index, and assignment-in-condition handling.
- Risks/study notes: good file to study result-value preservation vs ignored assignment results. Volatile struct assignment is the main semantic edge: CIR marks `cir.copy ... volatile`, LLVM expects `memcpy(..., i1 true)`.
