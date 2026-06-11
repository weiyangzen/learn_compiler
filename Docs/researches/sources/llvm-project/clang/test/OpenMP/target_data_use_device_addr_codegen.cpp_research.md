# Research: sources/llvm-project/clang/test/OpenMP/target_data_use_device_addr_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_addr_codegen.cpp`
- Purpose: detailed codegen test for `use_device_addr`, including combined `map(...) use_device_addr(...)`, member fields, references, array sections, VLAs, and OpenMP 6.0 `ptr[:]`.
- Important symbols/config:
  - Struct `S` owns scalar `a`, pointer `ptr`, reference `ref`, and array `arr`; `S::foo()` uses `target data` with several `map`/`use_device_addr` operands.
  - `main` repeats the pattern for local float variables and VLA; OMP60 adds `ptr[:]` and `argv[0][:]` mapping.
  - Checks exact `@.offload_sizes*` and `@.offload_maptypes*` constants for both top-level and member-function cases.
  - IR assertions show:
    - construction of baseptr/ptr/size arrays,
    - dynamic size computation for array sections and VLAs,
    - attach entries for pointer bases,
    - no offload runtime under `-fopenmp-simd`.
- Dependencies: OpenMP 5.x/6.0 clause semantics, reference lowering, VLA sizing, map-type flags like `RETURN_PARAM`, `PTR_AND_OBJ`, `MEMBER_OF`, `ATTACH`.
- Integration role: major regression harness for `use_device_addr` lowering and its interaction with normal map entries.
- Risks: extremely sensitive to internal map-entry ordering and exact flag composition; comments already note one suspicious size choice for `ptr[:]`.
- Study notes: one of the best files here for understanding how `use_device_addr` is represented in the mapper ABI.
