# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/MisExpect.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/MisExpect.h`
Purpose: utilities to compare `llvm.expect`-derived expectations against PGO weights and emit diagnostics for likely-misused hints. Important APIs: `checkBackendInstrumentation`, `checkFrontendInstrumentation`, `verifyMisExpect`, and the wrapper `checkExpectAnnotations`. Dependencies are IR instructions/functions/metadata context and vectors of 32-bit weights. Risk/study note: the header exposes a pure verification layer; correctness depends on metadata conventions and whether weights are frontend-attached or backend-lowered.
