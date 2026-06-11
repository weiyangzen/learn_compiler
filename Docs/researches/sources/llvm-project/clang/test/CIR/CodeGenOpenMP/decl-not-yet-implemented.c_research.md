# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenMP/decl-not-yet-implemented.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/decl-not-yet-implemented.c`
Purpose: negative test asserting CIR codegen rejects `#pragma omp threadprivate` with a NYI diagnostic. Important symbols: global `a` and expected error text `OMPThreadPrivateDecl`. Dependencies/integration: uses `-verify` instead of FileCheck, so the contract is diagnostic wording. Risks/study notes: diagnostic string is part of the test surface and therefore refactor-sensitive.
