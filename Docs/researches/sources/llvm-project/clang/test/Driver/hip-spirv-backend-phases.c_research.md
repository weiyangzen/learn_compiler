# Research: sources/llvm-project/clang/test/Driver/hip-spirv-backend-phases.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hip-spirv-backend-phases.c`
Purpose: verifies `-ccc-print-phases` for HIP SPIR-V pipelines in normal, RDC, device-only, and textual-output modes. Important symbols are the numbered phase graph nodes showing preprocess/compile/backend/offload/package/linker-wrapper sequencing. Integration role: phase-graph contract for the SPIR-V offload path. Study note: use this to understand structure; use the bindings test to understand concrete tool invocations.
