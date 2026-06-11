# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_codegen.cpp

Source group: `group-006008-048ab70e7f74`
Grouped report: `Docs/researches/groups/group-006008-048ab70e7f74_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_codegen.cpp`

- Purpose: IR/codegen regression test for `#pragma omp target` + `#pragma omp teams distribute simd collapse(2)`, checking both full OpenMP offload lowering and `-fopenmp-simd` lowering.
- Important symbols/config:
  - `CK1` covers `SS<T, X, Y>::foo()` and `teams_template_struct()`, using a fixed-size 2D member array.
  - `CK2` covers `tmain<T, n, m>()` and `main()`, including a VLA case (`int a[n][m]`).
  - `RUN:` lines exercise `powerpc64le` and `i386`, plus PCH round-trips and `-fopenmp` vs `-fopenmp-simd`.
  - `CHECK1/3/5/7/9/11/13/15` encode expected IR for each mode/target pair.
- Dependencies visible in the file:
  - Clang test harness: `%clang_cc1`, `FileCheck`, `-verify`.
  - OpenMP/offload ABI symbols expected in IR: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_8`, `__kmpc_for_static_fini`.
  - Generated globals/metadata such as `.offload_sizes`, `.offload_maptypes`, `__TGT_KERNEL_ARGUMENTS`, `llvm.access.group`, `llvm.loop`.
- Integration role:
  - Verifies collapse lowering linearizes nested loops into a single induction variable, then reconstructs `i`/`j` via division and remainder.
  - Checks host fallback outlined functions are emitted when target launch fails.
  - Confirms array mapping ABI for fixed-size arrays and VLAs, including size computation and captured bounds in kernel arguments.
  - Confirms `-fopenmp-simd` does not emit target offload runtime calls and instead lowers to local SIMD-style loop IR.
- Risks:
  - Very brittle to benign IR reshaping, ABI packing changes, alignment differences, or runtime entrypoint evolution.
  - Hard-coded trip counts like `56088` and `19` tie the test to current collapse math and loop normalization details.
  - Generated assertions are large; maintenance cost is high when codegen changes intentionally.
- Study notes:
  - Good reference for how Clang lowers collapsed OpenMP loops: one flat IV, `div`/`mul`/`sub` to recover original indices.
  - The VLA path is the most ABI-relevant part: dynamic extents are captured, mapped, and used in pointer arithmetic on the outlined function side.
  - Comparing `CHECK9/11` against `CHECK13/15` isolates the difference between offload-capable OpenMP and simd-only lowering.
