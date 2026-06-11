# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_codegen.cpp

Source group: `group-005853-8f99d04f8d08`
Grouped report: `Docs/researches/groups/group-005853-8f99d04f8d08_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_codegen.cpp`
Purpose: codegen regression test for `firstprivate` lowering on `target teams distribute parallel for`, including host fallback, nested outlined regions, lambdas, arrays, references, class types, and 32-bit vs 64-bit ABI differences.

Important symbols/configuration:
- `S<T>` is a small class with constructors/destructor and conversion operator; used to force object copy/destruction paths.
- `tmain<T>()` and `main()` each build firstprivate sets involving scalars, arrays, arrays of class objects, and references.
- `LAMBDA` splits coverage between a lambda capture case and a direct function case.
- `RUN:` matrix covers:
  - `-fopenmp` vs `-fopenmp-simd`
  - PCH + include-PCH path stability
  - `powerpc64le` target/offload vs `i386` target/offload
- `FileCheck` prefixes `CHECK1/3/8/10` encode architecture-specific IR expectations; SIMD mode uses `implicit-check-not="{{__kmpc|__tgt}}"`.

Dependencies/integration role:
- Anchors Clang IR contracts for:
  - emission of offload entry points `__omp_offloading_*`
  - packing firstprivate values into target kernel arguments
  - copying scalars/arrays/class objects into private storage inside outlined functions
  - destructor emission for class firstprivates
  - host fallback path through `__tgt_target_kernel` failure
  - nested teams + parallel outlined-function signatures and `__kmpc_*` runtime calls
- Also verifies no OpenMP runtime/offload calls are emitted under `-fopenmp-simd`.

Risks:
- Extremely brittle: line-number-based symbol suffixes, exact IR shape, calling convention, alloca ordering, memcpy style, and runtime ABI details are all asserted.
- Architecture-specific pointer-width and value-casting differences double the maintenance surface.
- Auto-generated assertions (`update_cc_test_checks.py`) reduce manual drift but still tightly couple to current IR.

Study notes:
- This is the highest ABI-sensitive file in the set.
- Key patterns to follow: firstprivate scalar promotion/casting, array element-wise/class copy handling, reference materialization via pointers, and destructor cleanup after outlined region completion.
- Comments describe intended lowering phases even before the `FileCheck` blocks.
