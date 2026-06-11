# Research: sources/llvm-project/clang/test/OpenMP/interop_irbuilder.cpp

Source group: `group-005875-75276a7bd8a6`
Grouped report: `Docs/researches/groups/group-005875-75276a7bd8a6_research.md`

## `sources/llvm-project/clang/test/OpenMP/interop_irbuilder.cpp`
- Purpose: exact LLVM IR regression test for IRBuilder-based lowering of `omp interop` directives, both free function and member-function cases.
- Important configuration: `-emit-llvm` with `FileCheck`; generated checks were produced by `utils/update_cc_test_checks.py`.
- Important symbols: `omp_interop_t`, `test1()`, `struct S::member_test()`, stack temporaries for dependency arrays, and runtime calls `__tgt_interop_init/use/destroy` plus `__kmpc_global_thread_num`.
- Dependencies: IRBuilder OpenMP lowering, `kmp_depend_info` layout, OpenMP runtime ABI, and C++ member access lowering.
- Integration role: verifies encoding of `target` vs `targetsync` as integer flags, propagation of `device(device_id)`, construction of `depend` metadata arrays, `nowait` lowering, and correct address selection for member field `interop`.
- Risks: very brittle to IR shape, temporary naming, and dependence encoding constants (`i8 1`, `i8 3`); any runtime ABI or IRBuilder refactor will require mass check updates.
- Study notes: compare `test1` and `S::member_test` to isolate how field-address computation changes while runtime call patterns stay the same.
