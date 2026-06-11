# Research: sources/llvm-project/clang/test/PCH/Inputs/type_aware_destroying_new_delete.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/type_aware_destroying_new_delete.h`
Purpose: fixture for type-aware allocation/deallocation and destroying delete serialization. Important symbols are `std::destroying_delete_t`, `std::type_identity`, classes `A`..`E` with various member/global `operator new/delete` signatures, and `in_pch_tests()` performing `new`/`delete` for each. Dependencies/integration: overload resolution for allocation functions, destroying delete, align_val_t, and PCH AST persistence. Risk/study note: this is ABI-significant because the selected allocation/deallocation signature changes codegen.
