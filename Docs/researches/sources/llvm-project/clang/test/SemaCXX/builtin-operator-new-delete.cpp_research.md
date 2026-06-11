# Research: sources/llvm-project/clang/test/SemaCXX/builtin-operator-new-delete.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-operator-new-delete.cpp`
Purpose: Sema coverage for `__builtin_operator_new` / `__builtin_operator_delete` overload resolution. Important symbols: replaceable, placement, aligned, sized, and explicitly non-usual `operator new/delete` overload sets; `ConvertsToTypes`; `test_dependent_call`. Dependencies/config: multiple standards, `-f(no-)sized-deallocation`, optional aligned allocation. Integration role: ensures the builtin only selects usual allocation/deallocation functions, diagnoses non-usual selections, preserves return types and `const` warnings, and handles dependent calls. Risks/study notes: highly coupled to feature macros like `__cpp_aligned_new` and `__cpp_sized_deallocation`.
