# Research: sources/llvm-project/clang/test/OpenMP/depobj_codegen.cpp

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/depobj_codegen.cpp`
Purpose: LLVM/Clang codegen regression test for `#pragma omp depobj` in C++ mode, including PCH replay and `-fopenmp` vs `-fopenmp-simd`. It verifies that full OpenMP lowers depobj operations to runtime calls and metadata layout, while SIMD-only mode emits no OpenMP runtime entrypoints.

Important symbols/configuration: `omp_depend_t` is modeled as `void *`; test drivers use `-emit-llvm`, `FileCheck`, and `expected-no-diagnostics`. `tmainc()` covers `depend(inout: omp_all_memory)`. Template `tmain(T argc)` covers `depend(in: argv, ([3][*(int*)argv][4])argv)`, `destroy`, and `update(inout)`. `main()` covers `depend(out: argc, argv)`, `destroy`, `update(mutexinoutset)`, and iterator-based dependence `iterator(char *p = argv[argc]:argv[0]:-1), out: p[0]`.

Dependencies/integration role: Strongly tied to Clang OpenMP lowering and the runtime ABI around `__kmpc_alloc`, `__kmpc_free`, `__kmpc_global_thread_num`, and `%struct.kmp_depend_info`. It also exercises AST/semantic lowering of shaped array expressions and iterator expansion into dependence lists.

Risks: The test is tightly coupled to exact IR structure, allocation sizes (`48`, `72`, `24` element size), flag encodings (`1`, `3`, `4`), and control-flow shape; runtime struct layout or canonicalization changes can break it without user-visible regression. The iterator case is especially brittle because it checks expanded arithmetic step by step.

Study notes: This file is useful for understanding how Clang represents depobj state as a heap block whose first slot stores the dependency count and whose following entries are `kmp_depend_info` records. It also shows how `destroy` frees the backing block and how `update(...)` mutates per-entry flag bytes in-place.
