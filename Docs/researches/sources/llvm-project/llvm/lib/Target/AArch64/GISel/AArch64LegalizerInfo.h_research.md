# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64LegalizerInfo.h

Source group: `group-006424-2334740c3d86`
Grouped report: `Docs/researches/groups/group-006424-2334740c3d86_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64LegalizerInfo.h`

Purpose: declaration surface for the AArch64 GlobalISel legalizer.

Important symbols/configuration:
- `class AArch64LegalizerInfo : public LegalizerInfo`.
- Public API overrides:
  - `AArch64LegalizerInfo(const AArch64Subtarget &ST)`
  - `legalizeCustom(...)`
  - `legalizeIntrinsic(...)`
- Private helpers mirror the custom legalization categories implemented in the `.cpp`.
- Stores `const AArch64Subtarget *ST`.

Dependencies:
- GlobalISel legality interfaces: `GISelChangeObserver`, `LegalizerHelper`, `LegalizerInfo`.
- MIR interfaces: `MachineRegisterInfo`.
- Forward declaration of `AArch64Subtarget`.

Integration role:
- Defines the target-specific legalizer object consumed by the AArch64 GlobalISel pipeline.
- The private helper list is a good map of which generic operations need AArch64-specific handling beyond declarative legality tables.

Risks:
- Header is thin, but the helper list is large; interface churn here propagates into a very large implementation file.
- `ST` is stored as a raw pointer to externally-owned subtarget state, so lifetime assumptions are implicit.

Study notes:
- Use this as an index into the `.cpp`; every helper name corresponds to a concrete legalization niche.
- The split between `legalizeCustom` and `legalizeIntrinsic` is architecturally important: generic opcode rewrites vs intrinsic-specific rewrites.
