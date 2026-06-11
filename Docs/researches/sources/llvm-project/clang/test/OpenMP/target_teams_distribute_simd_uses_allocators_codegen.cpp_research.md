# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_uses_allocators_codegen.cpp

Source group: `group-005969-99da4dd253fb`
Grouped report: `Docs/researches/groups/group-005969-99da4dd253fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_uses_allocators_codegen.cpp`
- Purpose: host-side codegen test for `uses_allocators(...)` on `target teams distribute simd`.
- Important symbols/configuration: local enum definitions for allocator handles/traits, `omp_alloctrait_t`, and `foo()` with `traits[10]` plus `my_allocator`. `CHECK` patterns verify mapped trait array metadata and runtime allocator init/destroy calls.
- Dependencies: Clang offload lowering plus OpenMP runtime entrypoints `__tgt_target_kernel`, `__kmpc_init_allocator`, and `__kmpc_destroy_allocator`. PCH replay is also covered.
- Integration role: checks that trait arrays are passed as mapped firstprivate-like data to the outlined target region, that allocator handles are materialized via runtime calls inside the region, and that cleanup happens on exit.
- Risks: ABI-sensitive constants like maptype values `673` and `288`, array byte size `160`, and pointer/int conversions are brittle across lowering changes. The test covers host IR only, not device-side behavior.
- Study notes: the key semantic distinction is that named allocators with trait lists require runtime construction/destruction, whereas predefined allocators are just clause operands. The `simd` form passes `i32 1` in the kernel launch where non-simd distribute does not.
