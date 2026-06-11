# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_codegen.cpp

Source group: `group-005991-c9916220c1c5`
Grouped report: `Docs/researches/groups/group-005991-c9916220c1c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_codegen.cpp`

Purpose: Clang OpenMP codegen regression test for `#pragma omp target` + `teams distribute parallel for`, checking host-side LLVM IR generation and fallback outlined functions. It covers explicit `num_teams/thread_limit`, cancellation, local VLAs, template/member-function cases, and a templated helper called from `main`.

Important symbols/configuration:
- `RUN:` lines drive `%clang_cc1` in multiple modes:
  - `-fopenmp` on `powerpc64le-unknown-unknown` with `powerpc64le-ibm-linux-gnu` target and on `i386-unknown-unknown` with `i386-pc-linux-gnu` target.
  - PCH round-trip (`-emit-pch`, `-include-pch`) to ensure pragma/codegen stability through precompiled headers.
  - `-fopenmp-simd` negative checks requiring no `__kmpc` or `__tgt` calls.
- `CK1`..`CK4` partition source scenarios:
  - `CK1`: `teams_argument_global(int n)` uses global `a[100]`, computed `te/th`, one loop with `cancel for`, one default teams loop.
  - `CK2`: `teams_local_arg()` uses VLA local storage and tests mapped dynamic extent handling.
  - `CK3`: template `SS<T, X, Y>::foo()` tests member access/offload mapping from a templated struct instance.
  - `CK4`: `main` plus `tmain<T, n>()` test nested usage with a VLA in `main` and fixed-size array in template code.
- `CHECK1/3/9/11/17/19/25/27` verify emitted IR for the above on 64-bit and 32-bit targets.
- The check prefix content validates construction of `__tgt_target_kernel` argument blocks, `.offload_sizes` / `.offload_maptypes`, outlined offload entrypoints, `__kmpc_push_num_teams`, `__kmpc_fork_teams`, `__kmpc_fork_call`, static loop init/fini, and `__kmpc_cancel` for the cancel case.

Dependencies:
- Clang test infrastructure: `%clang_cc1`, `FileCheck`, `-verify`, PCH temp `%t`.
- OpenMP runtime entrypoints visible in expected IR: `__tgt_target_kernel`, `__kmpc_global_thread_num`, `__kmpc_push_num_teams`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `__kmpc_cancel`.
- LLVM intrinsics for VLA stack management and copies: `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.

Integration role:
- This is a frontend regression/specification test for Clang’s OpenMP lowering pipeline, especially the ABI shape of host-generated offload stubs and outlined functions.
- It also asserts target-architecture-sensitive lowering differences: 64-bit paths pass/count/map scalars as `i64`, while i386 keeps many values as `i32`, and pointer-array alignments differ accordingly.
- The `-fopenmp-simd` runs act as a guard that these pragmas should not trigger full OpenMP runtime/offload emission in SIMD-only mode.

Risks:
- Highly brittle to IR refactors: symbol names, struct field order in `__tgt_kernel_arguments`, mapping array layout, or loop-lowering details can break checks even if semantics stay correct.
- Line-number-coupled region names (`..._l28`, `..._l35`, etc.) make edits above pragma sites noisy.
- Architecture-specific expectations are duplicated heavily; changes in integer widening, pointer alignment, or VLA lowering must update many checks.
- The cancel test depends on a precise `__kmpc_cancel` control-flow shape, which is easy to perturb during lowering cleanup.

Study notes:
- Read each `CK*` source block first, then match it to its `CHECK*` region to see how one pragma becomes: host launch setup -> outlined fallback function -> team-level outlined body -> parallel-for outlined body.
- `CK1` is the best reference for explicit team/thread clauses and cancel lowering.
- `CK2` shows how VLAs become extra mapped scalar arguments plus dynamic byte-size entries in `DOTOFFLOAD_SIZES`.
- `CK3` shows member-array mapping: base pointer is `this`, device pointer is the member subobject.
- `CK4` contrasts runtime-sized local arrays in `main` with compile-time-sized arrays in template instantiation, and shows how explicit `num_teams/thread_limit` are packed into kernel launch metadata.
