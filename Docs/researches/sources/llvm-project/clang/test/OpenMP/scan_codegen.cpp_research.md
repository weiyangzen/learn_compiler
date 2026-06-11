# Research: sources/llvm-project/clang/test/OpenMP/scan_codegen.cpp

Source group: `group-005910-dd26ea4ff95e`
Grouped report: `Docs/researches/groups/group-005910-dd26ea4ff95e_research.md`

## `sources/llvm-project/clang/test/OpenMP/scan_codegen.cpp`
- Purpose: LLVM IR codegen test for `omp scan` lowering, including inclusive and exclusive scans and class-type reductions inside `omp simd`.
- Important symbols/configuration: `baz()` tests scalar `int a` with `reduction(inscan, + : a)` and `#pragma omp scan inclusive(a)`; `xyz()` tests array-of-class reduction `S s[2]` with constructors, destructors, `operator+`, and assignment during exclusive scan lowering. `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` enforces no runtime calls in simd-only mode.
- Dependencies: Clang OpenMP SIMD lowering, C++ object lifetime codegen, `FileCheck`. Visible ABI-relevant pieces are constructor/destructor calls and array copy/reduction loops in generated IR.
- Integration role: checks that scan lowering splits loop bodies into dispatch/input/reduce/scan/continue phases and correctly materializes private reduction state, including non-trivial object arrays.
- Risks: extremely sensitive to CFG structure and lifetime-codegen details; any change in temporary materialization, copy elision, or array destruction ordering may require updates.
- Study notes: `baz()` is the minimal scalar model of scan lowering. `xyz()` is the important stress case: exclusive scan needs a temporary copy of the original reduction object, reduction into the shared value, restoration of private state from the temporary, then structured destruction of temporaries and private arrays.
