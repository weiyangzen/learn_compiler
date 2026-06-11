# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_private_codegen.cpp

Source group: `group-005997-0c6284780c66`
Grouped report: `Docs/researches/groups/group-005997-0c6284780c66_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_private_codegen.cpp`
Purpose: IR/codegen regression test for `#pragma omp target` + `teams distribute parallel for private(...)`, covering normal C++ code, template instantiation, PCH reuse, lambda capture form, two target ABIs (`powerpc64le`, `i386`), and `-fopenmp-simd` suppression of OpenMP runtime/offload calls.

Important symbols/configuration: `St` and `S<T>` give non-trivial constructors/destructors and copy behavior; `volatile` globals `g`/`g1` force observable loads/stores; `tmain<T>()` exercises private scalar, array, object-array, and reference cases; `main()` has a non-lambda path with `private(t_var, vec, s_arr, var, sivar)` and a `LAMBDA` path with `private(g, g1, sivar)`. The `RUN:` lines validate direct compile, PCH compile/use, and separate check prefixes `CHECK1`/`CHECK3`/`CHECK9`.

Dependencies: Clang `-cc1`, OpenMP target codegen, FileCheck, and runtime entry points visible in expected IR: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`. ABI differences are explicit in pointer sizes, alignments, and memcpy intrinsics (`i64` vs `i32` lengths).

Integration role: Confirms how Clang lowers `private` variables into outlined team/parallel functions, including per-thread allocas, constructor/destructor loops for private arrays of class type, materialization of private references, kernel argument packaging via `__tgt_target_kernel`, and host fallback calls when offload launch fails. The lambda checks verify private handling when captures are rewritten into closure fields.

Risks: Very brittle to line movement, mangling changes, runtime API shape changes, and ABI/layout changes. The test hard-codes exact outlined-function structure and numeric bounds, so unrelated codegen refactors can break it. `-fopenmp-simd` cases only assert absence of runtime calls, so they are narrower than the full OpenMP paths.

Study notes: Compare `CHECK1` vs `CHECK3` for 64-bit vs 32-bit lowering, and `CHECK9` for lambda capture rewriting. The most useful patterns are the private object lifecycle around `s_arr`/`var`, the different lowering of `var` in the templated path, and the separation between team-level and parallel-level outlined functions.
