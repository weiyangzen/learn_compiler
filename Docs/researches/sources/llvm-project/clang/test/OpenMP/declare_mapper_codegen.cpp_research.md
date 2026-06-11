# Research: sources/llvm-project/clang/test/OpenMP/declare_mapper_codegen.cpp

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_mapper_codegen.cpp`
- Purpose: large IR codegen suite for `declare mapper`, spanning plain members, templates, nested mappers, array sections, `present`, iterator forms, `target`/`target data`/`target update`, and `nowait`.
- Important symbols/config: macro partitions `CK0`..`CK5`; mapper functions like `@.omp_mapper...`; runtime hooks `__tgt_push_mapper_component`, `__tgt_target_kernel`, `__kmpc_omp_target_task_alloc`, `__tgt_target_data_*_mapper`; type arrays `SIZES/TYPES`; classes `C`, `B`, template `C<T>`, `myvec_t`.
- Dependencies: OpenMP target offloading ABI, host/device mapping descriptors, task runtime entrypoints, 32-bit vs 64-bit layout differences, versioned OpenMP 5.2 iterator support.
- Integration role: this is the main executable spec for how Clang lowers user-defined mappers into runtime component pushes and task/offload argument packaging.
- Risks/study notes: highly ABI-sensitive. Many checks encode exact bit flags (`35`, `288`, `0x1001`, `0x1002`) and structure sizes; any runtime flag or record-layout change breaks it. Good file for learning mapper lowering phases: initial implicit container push, per-member push, deletion-path handling, then per-directive packaging.
