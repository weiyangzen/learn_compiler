# Research: sources/llvm-project/clang/test/Modules/Inputs/PR137102/type_aware_destroying_new_delete.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR137102/type_aware_destroying_new_delete.h`
Fixture for type-aware/destroying new-delete lookup across members, templates, and global operators. Important symbols `A`..`E`, `std::destroying_delete_t`, `std::type_identity`, and `in_module_tests`. Risk/study: operator lookup correctness, not runtime behavior, is the target.
