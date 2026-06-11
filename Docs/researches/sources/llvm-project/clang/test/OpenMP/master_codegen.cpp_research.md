# Research: sources/llvm-project/clang/test/OpenMP/master_codegen.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_codegen.cpp`
Purpose: LLVM IR codegen test for `#pragma omp master`, including normal codegen, IRBuilder path, PCH reuse, and `-fopenmp-simd` no-runtime behavior. It checks both basic control flow and EH termination paths.
Important symbols/configuration: `foo()` may throw, `main`, lambda cases, `parallel_master`, and FileCheck prefixes `ALL`, `NORMAL`, `IRBUILDER`, `TERM_DEBUG`, `SIMD-ONLY0`. Key runtime calls are `__kmpc_global_thread_num`, `__kmpc_master`, and `__kmpc_end_master`.
Dependencies/integration: validates CGOpenMPRuntime lowering, debug locations, exception-cleanup emission, and the distinction between full OpenMP and SIMD-only modes. Lambda cases ensure capture contexts do not suppress master lowering.
Risks/study notes: very sensitive to IR shape, branch layout, and debug metadata placement. Use it when touching master-region lowering or IRBuilder/non-IRBuilder parity.
