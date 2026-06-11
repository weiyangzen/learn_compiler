# Research: sources/llvm-project/clang/test/OpenMP/atomic_capture_codegen.cpp

Source group: `group-005844-5f9dc27ceff9`
Grouped report: `Docs/researches/groups/group-005844-5f9dc27ceff9_research.md`

## `sources/llvm-project/clang/test/OpenMP/atomic_capture_codegen.cpp`
Purpose: exhaustive Clang codegen test for `#pragma omp atomic capture` lowering in C mode. It verifies how many OpenMP capture forms map to direct LLVM atomics (`atomicrmw`), CAS loops (`cmpxchg`), libatomic-style helpers (`__atomic_load`, `__atomic_compare_exchange`), runtime flushes, and register intrinsics.

Important symbols/configuration:
- `// RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, with and without `-fopenmp-version=50`, plus PCH round-trips.
- `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` asserts SIMD-only mode does not pull in OpenMP runtime/offload calls.
- Globals span `_Bool`, integer widths, FP types, complex types, vector types (`int4`, `float2`), bitfields, and a global register variable `register int rix __asm__("esp");`.
- `main()` is a dense matrix of atomic-capture examples covering pre/post inc/dec, compound assignments, block capture forms, memory-order clauses (`relaxed`, `release`, `acquire`, `acq_rel`, `seq_cst`), vector element updates, bitfield updates, complex arithmetic, and register-backed storage.

Dependencies/integration role:
- Depends on Clang `cc1`, FileCheck, LLVM IR atomic ops, OpenMP parsing/lowering, and target-specific x86_64 Darwin data layout details.
- Validates front-end lowering choices for OpenMP capture semantics across scalar, aggregate-like, and awkward storage cases.
- Confirms OpenMP 5.0 `seq_cst` emits `__kmpc_flush` in checked cases.

Risks:
- Highly brittle to IR-shape changes: many checks pin exact op kinds, temp patterns, and memory orderings.
- Target-sensitive cases rely on `x86_fp80`, `i128`, packed layout, and the `"esp"` register choice.
- Some complex-number blocks intentionally skip arithmetic detail checks, so regressions inside the calculation sequence could evade detection if ABI/helper usage stays similar.

Study notes:
- Direct `atomicrmw` is used when LLVM has a matching primitive op; otherwise Clang synthesizes CAS retry loops.
- Complex values and non-native widths often fall back to `__atomic_*` helpers.
- Bitfield/vector coverage is especially useful for understanding how Clang atomically updates subobject storage via load-mask-insert-CAS patterns.
