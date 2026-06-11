# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_collapse_codegen.cpp

Source group: `group-005965-c9ae7e3d6e5f`
Grouped report: `Docs/researches/groups/group-005965-c9ae7e3d6e5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_collapse_codegen.cpp`
- Purpose: exhaustive codegen test for `collapse(2)` on `target teams distribute simd`, covering template-fixed bounds, VLAs/runtime bounds, host offload lowering, target outlined functions, and `-fopenmp-simd` fallback codegen.
- Important symbols/configuration: `SS<T, X, Y>::foo()` and `teams_template_struct()` cover compile-time bounds; `tmain<T,n,m>` and `main` cover fixed local arrays plus VLA-based runtime extents. `CK1` and `CK2` macros split the scenarios; many `CHECK*` prefixes separate 64-bit/32-bit and full OpenMP vs simd-only modes.
- Dependencies: Clang codegen for offload descriptors (`__tgt_target_kernel`, `__tgt_kernel_arguments`), OpenMP runtime loop scheduling (`__kmpc_fork_teams`, `__kmpc_for_static_init_*`, `__kmpc_for_static_fini`), LLVM loop metadata, and `llvm.stacksave/stackrestore` for VLAs.
- Integration role: verifies the flattening of collapsed nests into a single induction space, reconstruction of original `i/j` indices by division/remainder, correct mapping arrays/sizes for offload, and architecture-specific pointer-width differences.
- Risks: extremely brittle because it matches large IR slices, exact struct field positions, mapping-array layouts, and pointer-size-dependent allocas; any optimizer or ABI layout change can invalidate many checks at once.
- Study notes: strong reference for how collapsed loops are linearized in both host fallback and target outlined code, and for how VLA extents become additional mapped kernel arguments in offload lowering.
