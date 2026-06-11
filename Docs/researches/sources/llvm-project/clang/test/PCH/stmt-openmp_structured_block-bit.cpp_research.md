# Research: sources/llvm-project/clang/test/PCH/stmt-openmp_structured_block-bit.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/stmt-openmp_structured_block-bit.cpp`
Purpose: ensures OpenMP structured-block bookkeeping bits survive PCH deserialization. The source contains `#pragma omp parallel` followed by a null statement; the AST dump checks the exact `OMPParallelDirective` / `CapturedStmt` structure and implicitly that no stray `openmp_structured_block` bit is emitted. Integration role is serialized statement flags in OpenMP AST nodes.
