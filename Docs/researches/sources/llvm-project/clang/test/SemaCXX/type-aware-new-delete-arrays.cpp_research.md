# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-arrays.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-arrays.cpp`
Purpose: array form coverage for type-aware `new[]` / `delete[]`, including delete/new mismatch warnings. Important symbols: `BasicTypeAwareArrayAllocator`, `BasicTypeAwareNonArrayAllocator`, `WorkingTypeAwareAllocator`, and calls `new T[10]`, `delete[]`, `delete`. Dependencies/integration: C++26 extension with aligned/sized delete flags; verifies array typed operators are distinct from scalar ones and that standard new/delete mismatch warnings still fire. Risks/study notes: useful to see that array-specific typed operators are resolved independently of scalar typed operators.
