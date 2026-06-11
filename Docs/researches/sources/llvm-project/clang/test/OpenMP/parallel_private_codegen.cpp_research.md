# Research: sources/llvm-project/clang/test/OpenMP/parallel_private_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_private_codegen.cpp`
- Purpose: large IR regression for `#pragma omp parallel private(...)`, including class members, bit-fields, references, custom allocator clause, aligned storage, templates, lambdas, and blocks.
- Important symbols/configuration: `S<T>` provides trivial-looking but non-POD ctor/dtor paths; `SS` tests privatization of members `a`, bit-field `b`, and reference `c` inside constructors and nested lambdas/blocks; `SST<T>` adds `allocate(omp_large_cap_mem_alloc:a)` to exercise runtime allocation/free for private copies. `tmain<T>()` and `main()` test arrays, aligned vars, statics, and nested captures.
- Dependencies: expects `__kmpc_fork_call`, `__kmpc_alloc`, and `__kmpc_free` in full OpenMP mode, and no runtime calls in `-fopenmp-simd`. FileCheck pins generated outlined functions, constructors/destructors, lambda/block capture records, and alignment of private allocas.
- Integration role: verifies that private variables are copied as new storage in outlined regions, constructors/destructors run for class privates and arrays, reference members are re-bound through temporary storage, and allocator clauses lower to runtime allocation per thread.
- Risks: extremely brittle due to deep inspection of generated helper names, exact capture layouts for lambdas/blocks, and alignment details. It also couples OpenMP lowering to host ABI/block ABI behavior.
- Study notes: the key contrast is between ordinary outlined parallel functions, lambda-generated outlined functions, and block invoke functions; all must privatize the same logical entities differently.
