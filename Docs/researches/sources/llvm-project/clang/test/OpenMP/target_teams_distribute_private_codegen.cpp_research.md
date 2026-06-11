# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_codegen.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_codegen.cpp`
Purpose: extensive codegen regression coverage for `private(...)` on `target teams distribute`, including 64-bit and 32-bit targets, `-fopenmp` vs `-fopenmp-simd`, PCH reuse, and a lambda-specific path under `LAMBDA`.

Important symbols/configuration: `St` and template `S<T>` provide non-trivial constructors/copy/destructors; globals `g` and `g1` test volatile/reference handling. `tmain<T>()` privatizes a scalar, raw array, array of class objects, and a reference-backed variable. `main()` has a normal path and a lambda/nested-lambda path. `CHECK1`, `CHECK3`, and `CHECK9` split FileCheck expectations by target/mode.

Dependencies/integration role: verifies offload entry generation through `__tgt_target_kernel`, outlined team functions via `__kmpc_fork_teams`, loop scheduling via `__kmpc_for_static_init_4`/`fini`, and correct construction/destruction of privatized class objects and arrays. The `-fopenmp-simd` runs assert absence of OpenMP/offload runtime calls.

Risks/study notes: this file is very sensitive to ABI details, alignment, outlined function signatures, and ctor/dtor lowering. Key behavior to study: arrays of class types get element-wise ctor/dtor loops; `private(var)` for a reference source lowers as a new local object plus temporary pointer/reference plumbing; lambda captures are materialized explicitly in the outlined region.
