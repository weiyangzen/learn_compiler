# Research: sources/llvm-project/clang/test/OpenMP/target_vtable_omp_indirect_call_lookup.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_vtable_omp_indirect_call_lookup.cpp`
- **Purpose:** checks that virtual calls in device code are routed through `__llvm_omp_indirect_call_lookup`, which is OpenMP’s device-side indirection mechanism.
- **Important symbols/config:** `Base`/`Derived` are in `declare target`; `pointer1` and `pointer2` point to base and derived objects mapped into a target region; four virtual calls are each matched with `CK1-DAG` lookup checks.
- **Dependencies/integration:** guarded by `CK1` and `HEADER`; compiled for NVPTX OpenMP CUDA mode with host IR import, then scanned for lookup calls rather than direct callee references.
- **Risks/study notes:** focused narrowly on indirect-call lookup insertion; it does not assert which resolved function each vtable slot ultimately selects.
