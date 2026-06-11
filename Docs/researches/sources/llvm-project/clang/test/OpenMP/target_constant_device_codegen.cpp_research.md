# Research: sources/llvm-project/clang/test/OpenMP/target_constant_device_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_constant_device_codegen.cpp`
- Purpose: checks constant device selection in `target nowait` lowering when the `device(...)` clause is absent vs explicitly `device(1)`.
- Important symbols/config:
  - `foo(int n)` has two empty `target` regions with identical `depend(...)` clauses; one omits `device`, the other uses `device(1)`.
  - FileCheck only asserts the `__kmpc_omp_target_task_alloc` device-id argument: `-1` for default device and `1` for explicit device 1.
- Dependencies: OpenMP task-based target lowering, VLA handling (`double cn[5][n]`), `depend` clause lowering.
- Integration role: regression guard for the runtime task-allocation ABI argument that selects target device.
- Risks: narrow coverage; it validates the device-id constant only, not the full dependence payload.
- Study notes: read as a minimal ABI-value test rather than a general target-data/codegen test.
