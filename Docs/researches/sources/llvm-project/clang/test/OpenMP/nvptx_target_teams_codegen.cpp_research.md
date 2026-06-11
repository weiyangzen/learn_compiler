# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_codegen.cpp

Source group: `group-005886-b44cf0dd1a38`
Grouped report: `Docs/researches/groups/group-005886-b44cf0dd1a38_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_teams_codegen.cpp`
- Purpose: verifies NVPTX lowering for `#pragma omp target teams`, including `if` clauses, scalar capture/boxing, and nested `parallel` regions inside a target teams region.
- Important source shape: `ftemplate<char>(int n)` contains four target teams regions:
  - `if(0)` on `b[2] += 1`
  - `if(1)` on `a = '1'`
  - `if(n>40)` on `aa = 1`
  - unconditional `target teams` containing two nested `#pragma omp parallel` directives before `aa = 1`
- Important checked symbols/configuration:
  - `RUN:` matrix covers `powerpc64le -> nvptx64` and `i386 -> nvptx`, with the 32-bit path also compiled under exceptions.
  - Device entry always goes through `__kmpc_target_init` / `__kmpc_target_deinit`.
  - Scalar captures are passed as widened integer values (`i64` on 64-bit, `i32` on 32-bit), then reinterpreted via local `*_CASTED` allocas before outlined calls.
  - Nested parallel lowering is validated with chained outlined functions and `__kmpc_parallel_60(...)`, plus captured-variable arrays (`CAPTURED_VARS_ADDRS`).
- Dependencies visible here: Clang OpenMP offload codegen, FileCheck, OpenMP runtime hooks `__kmpc_target_init`, `__kmpc_global_thread_num`, `__kmpc_parallel_60`, `__kmpc_target_deinit`.
- Integration role: this file checks the ABI and outlining strategy Clang uses when a target region encloses teams-level work and nested parallel regions, especially for small scalar types like `char` and `short`.
- Risks:
  - The test does not directly assert host-side `if` fallback behavior; it validates the generated device entrypoints that exist for those regions.
  - Scalar boxing via integer-width casts is subtle and ABI-sensitive; backend or frontend adjustments can require broad check updates.
  - The nested `parallel` case is structurally deep, so minor outlining policy changes can cause large diffs.
- Study notes:
  - The `a = '1'` case is a clean example of how a `char` capture is widened into the device ABI and written back as `i8 49`.
  - The `aa` cases show the same pattern for `short`, making this file useful for studying small-integer promotion on device entry.
  - The repeated outlined suffix chain (`_omp_outlined`, `_omp_outlined_omp_outlined`, etc.) reflects nested OpenMP region expansion order.
