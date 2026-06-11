# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_firstprivate_codegen.cpp

Source group: `group-005884-a18c01885207`
Grouped report: `Docs/researches/groups/group-005884-a18c01885207_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_firstprivate_codegen.cpp`
Purpose: verifies NVPTX lowering of `firstprivate` for scalars, arrays, aggregates, pointers, member-function captures, templates, static functions, and `const` parameters.

Important symbols/configuration: `TT`, `S1`, `foo`, `ftemplate`, `fstatic`, `fconst`, `bar`; `TCHECK`, `TCHECK-64`, `TCHECK-32`. The checks distinguish scalar firstprivate (store incoming value into local alloca) from aggregate/array firstprivate (private allocas plus `llvm.memcpy` from incoming storage). Integration role: protects ABI/codegen for firstprivate capture materialization in target kernels. Risks/study notes: the test explicitly checks absence of unnecessary extra allocas and that pointer firstprivate is passed through without creating another private pointee. Good study file for the difference between by-value scalar capture and deep copy of local aggregate state.
