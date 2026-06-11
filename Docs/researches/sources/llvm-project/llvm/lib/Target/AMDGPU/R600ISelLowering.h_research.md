# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600ISelLowering.h

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ISelLowering.h`
- Purpose: declaration surface for the R600 target-lowering implementation.
- Key symbols: `R600TargetLowering`, overrides for custom inserter, lowering hooks, DAG combine, result replacement, calling convention analysis, misaligned-access policy, trunc-store combining, post-isel folding, and atomic expansion.
- Important private helpers declared here:
  - implicit-parameter and frame-index lowering
  - vector-element lowering
  - private-memory load/store helpers
  - select/trig/shift/overflow lowering
  - swizzle optimization and constant-buffer load support
  - operand folding helpers
- Integration role: shows the subsystem boundaries: DAG legality/lowering, MIR pseudo expansion, and post-isel canonicalization all live in one target-lowering class.
- Risks: declaration includes `lowerImplicitParameter(MachineInstr*, ...)` with no visible definition in this subset; likely defined elsewhere or dead. That is worth verifying if researching linkage/completeness.
- Study notes: use this as an index into the `.cpp`; the helper list maps almost one-to-one to major backend problem areas.
