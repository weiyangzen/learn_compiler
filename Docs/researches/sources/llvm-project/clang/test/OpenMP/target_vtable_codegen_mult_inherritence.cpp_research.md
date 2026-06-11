# Research: sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_mult_inherritence.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_vtable_codegen_mult_inherritence.cpp`
- **Purpose:** regression test for vtable emission with multiple inheritance in OpenMP target code.
- **Important symbols/config:** `Base_1`, `Base_2`, `Derived : public Base_1, public Base_2`, all wrapped in `#pragma omp begin/end declare target`; `target data map(derived)` plus device calls through `Base_1 *p1`.
- **Dependencies/integration:** checks `_ZTV6Base_1`, `_ZTV6Base_2`, and `_ZTV7Derived` in device IR, ensuring parent-class vtables remain available when a derived object is mapped.
- **Risks/study notes:** only the `Base_1` view is exercised inside the target region, so secondary-base dispatch layout is covered indirectly through symbol emission, not through explicit calls via `Base_2*`.
