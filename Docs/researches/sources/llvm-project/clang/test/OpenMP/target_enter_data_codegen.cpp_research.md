# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_codegen.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_codegen.cpp`
Purpose: FileCheck-based codegen coverage for `#pragma omp target enter data` lowering on host, with separate `CK1..CK5` blocks for plain mapping, `present`, struct-member section mapping, no-target-device cases, and host-vs-target-device compilation behavior.

Important symbols/configuration: `ST<T>`/`STT<T>`, globals `gb` and `gc`, VLA `lb[arg]`, and constant check vars like `SIZE00`, `MTYPE04`, `KMP_TASK_T_WITH_PRIVATES`. `RUN` lines exercise `-fopenmp` vs `-fopenmp-simd`, PPC64LE vs i386, PCH reuse, and for `CK4` also `-fopenmp-is-target-device` with a host IR file. Core runtime entry points checked are `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__tgt_target_data_begin_mapper`, and `__tgt_target_data_begin_nowait_mapper`.

Dependencies/integration role: This is tightly coupled to Clang OpenMP codegen, target task lowering, map-type flag encoding, and target/host split compilation. The `SIMD-ONLY` checks ensure OpenMP SIMD mode emits no offloading/runtime calls.

Risks/study notes: Many checks depend on ABI-sensitive layout differences (`KMP_PRIVATES_T` order differs on 32/64-bit), numeric map-type bitmasks (`1025`, `1029`, `0x4000`, `0x1001`, `0x1405`), and exact attach lowering for pointer members like `gb.b[:3]`. Good file to study task-based lowering of `nowait`, `present/always/close` bit composition, and the special “no target devices” / target-device-side suppression behavior.
