# Research: sources/llvm-project/clang/test/OpenMP/target_exit_data_codegen.cpp

Source group: `group-005923-71cb95f59a26`
Grouped report: `Docs/researches/groups/group-005923-71cb95f59a26_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_codegen.cpp`
Purpose: FileCheck-based host codegen coverage for `#pragma omp target exit data`, mirroring the enter-data test but checking `end`/unmapping semantics.

Important symbols/configuration: `CK1..CK4` cover `from`, `release`, `delete`, `always`, `close`, `nowait`, member-section mapping, no-target-device behavior, and struct member access via `ST<T>` / `STT<T>`. It checks `__tgt_target_data_end_mapper`, `__tgt_target_data_end_nowait_mapper`, and target-task allocation paths for `nowait`.

Dependencies/integration role: Validates OpenMP exit-data lowering, map-type bit encodings (`2`, `6`, `1026`, `1030`, `0x404`), and ABI-dependent private-struct layout across 32/64-bit hosts. `SIMD-ONLY` blocks again ensure no runtime emission in `-fopenmp-simd` mode.

Risks/study notes: Pointer-section lowering differs from enter-data because `release/delete/from` do not use attach in the same way. Good study file for seeing how exit-data converts to `end_mapper` calls and how `nowait` becomes a target task wrapper.
