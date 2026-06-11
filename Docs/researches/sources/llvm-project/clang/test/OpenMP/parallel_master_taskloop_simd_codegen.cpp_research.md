# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp/chunk-b9e5182b00d8-00001-of-00002_research.md` |
| 2 | 262144-290141 | `Docs/researches/chunks/sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp/chunk-b9e5182b00d8-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b9e5182b00d8-00001-of-00002`

This chunk is the first half of an LLVM/Clang regression test for `parallel master taskloop simd` codegen in `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp`. Its purpose is to verify how Clang lowers several OpenMP 4.5 directive variants into LLVM IR, both in full OpenMP mode (`-fopenmp`) and in SIMD-only mode (`-fopenmp-simd`), and to ensure the same behavior survives PCH serialization/deserialization. The executable source is intentionally small: `main` contains three pragma cases with `priority`, `grainsize`, `if`, `collapse(2)`, `num_tasks`, `lastprivate`, and `aligned`; `struct S` tests the same directive inside a constructor with `shared`, `num_tasks`, and `final`; global `s(1)` forces static initialization coverage.

Important configuration is all in the `RUN:` lines and check prefixes. `CHECK1/2/3` cover full OpenMP codegen across direct compile and PCH paths, while `CHECK5/6/7` cover `-fopenmp-simd`; the missing later chunk likely contains the rest of `CHECK7/8`. The test is auto-maintained via `utils/update_cc_test_checks.py`, which explains the dense IR assertions and the normalized regexes for generated names. Visible generated symbols include `main.omp_outlined`, `main.omp_outlined.1`, `main.omp_outlined.4`, task entry helpers like `.omp_task_entry.` / `.omp_task_entry..3/.6/.8`, duplication/private mapping helpers `.omp_task_dup.` and `.omp_task_privates_map.`, plus constructor lowering through `_ZN1SC2Ei.omp_outlined`. These checks assert specific OpenMP runtime calls such as `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_serialized_parallel`, and `__kmpc_end_*`, alongside LLVM intrinsics like `llvm.memset`, `llvm.memcpy`, `llvm.assume`, and `llvm.experimental.noalias.scope.decl`.

Integration-wise, this file sits at the Clang frontend/runtime boundary: it proves that directive parsing plus semantic lowering produce the expected ABI-facing runtime protocol and loop-shape metadata. A key visible contrast is that full OpenMP mode emits outlined parallel regions and task runtime calls, while `-fopenmp-simd` falls back to direct loop IR with vectorization/access-group metadata instead of OpenMP runtime orchestration. Risks are mostly test-maintenance risks: the assertions are highly coupled to IR shape, helper naming, task struct layout, and metadata placement, so benign codegen refactors can cause broad churn. Study notes: focus first on the small source pragmas, then map each to its corresponding outlined/task helper in `CHECK1`; after that, compare `CHECK1` vs `CHECK5` to understand the semantic difference between full OpenMP lowering and SIMD-only lowering.

### Chunk 2: `chunk-b9e5182b00d8-00002-of-00002`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_codegen.cpp`

This chunk is the tail of a Clang OpenMP codegen test. It consists entirely of `FileCheck` expectations for emitted LLVM IR, focused on `parallel master taskloop simd` lowering and SIMD loop metadata under one or more target/check configurations.

Important visible symbols and checked IR:

- `@main(i32, ptr)` is checked under `CHECK8`.
- `@__cxx_global_var_init`, `_GLOBAL__sub_I_parallel_master_taskloop_simd_codegen.cpp`, `_ZN1SC1Ei`, and `_ZN1SC2Ei` verify static initialization and C++ constructor lowering for a visible `S` object.
- OpenMP/SIMD control flow is asserted through labels such as `omp.inner.for.cond`, `omp.inner.for.body`, `omp.inner.for.inc`, `omp.inner.for.end`, `simd.if.then`, `simd.if.end`, and `omp_if.then/else/end`.
- Loop induction variables are explicitly checked as `i32` or `i64` allocas such as `.omp.iv`, `.omp.lb`, and `.omp.ub`.
- SIMD access grouping is validated with `!llvm.access.group [[ACC_GRP...]]` and loop metadata such as `!llvm.loop [[LOOP...]]`.
- Alignment/non-null metadata is checked on local pointer reloads using `!nonnull` and `!align`.

Dependencies and test integration:

- This is not runtime code; it is LLVM IR pattern validation for Clang’s OpenMP code generator.
- It depends on LLVM `FileCheck` syntax and Clang’s stable-enough IR emission for the selected OpenMP constructs.
- The check prefixes `CHECK7` and `CHECK8` indicate multiple RUN configurations earlier in the file, likely differing by target, OpenMP mode, optimization, or architecture. Only the expectations are visible here.

Behavior under test:

- Canonical loop lowering for simple `for` loops with bounds `0..9`.
- SIMD loop metadata attachment on vectorizable OpenMP regions.
- Conditional SIMD execution via `simd.if.then` / `simd.if.end`.
- OpenMP `if` clause lowering into `omp_if.then` and `omp_if.else`, with access-group metadata only on the SIMD-enabled path.
- Collapsed/nested loop index reconstruction using division/modulo-style arithmetic over a flattened `i64` induction variable.
- Constructor codegen for `S::S(int)`, including loop initialization and final assignment into a struct field.

Risks and maintenance notes:

- These checks are very sensitive to IR naming, basic block structure, arithmetic canonicalization, metadata placement, and target data layout.
- Small frontend or LLVM optimizer/codegen changes can break this test even if semantics remain correct.
- The repeated arithmetic checks around flattened loop indices are especially brittle.
- Metadata checks are important: losing `!llvm.access.group` or loop metadata would weaken SIMD/vectorization guarantees.
- Because this is a partial chunk, source pragmas, RUN lines, target triples, and the original C++ statements are not visible; avoid drawing conclusions about exact OpenMP clauses beyond what the checked IR proves.
