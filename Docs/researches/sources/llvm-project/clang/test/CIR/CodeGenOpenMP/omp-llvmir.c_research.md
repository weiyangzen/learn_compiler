# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenMP/omp-llvmir.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/omp-llvmir.c`
Purpose: end-to-end comparison of a simple OpenMP parallel loop across CIR, CIR-lowered LLVM IR, and original Clang LLVM IR. Important symbols: `main`, outlined parallel helper, `%__kmpc_fork_call`; CIR side shows `omp.parallel` plus `cir.for`, LLVM side shows outlined function ABI. Dependencies/integration: validates both CIR frontend generation and lowering pass behavior against legacy codegen. Risks/study notes: useful study artifact for the current structural mismatch between CIR-lowered LLVM and OGCG while preserving semantics.
