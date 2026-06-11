# Research: sources/llvm-project/llvm/lib/Target/ARC/ARC.td

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARC.td`
- Purpose: ARC target TableGen entry point declaring subtarget features, including core target description files, and registering the target.
- Important symbols:
  - `FeatureNORM`: toggles `Xnorm` support.
  - Includes: `ARCRegisterInfo.td`, `ARCInstrInfo.td`, `ARCCallingConv.td`.
  - `defm : RemapAllTargetPseudoPointerOperands<GPR32>;`
  - `Proc` processor class and `def : Proc<"generic", []>;`
  - `def ARC : Target { let InstructionSet = ARCInstrInfo; }`
- Dependencies and integration:
  - Pulls in LLVM’s generic `Target.td`.
  - Acts as the ARC backend’s top-level TableGen aggregation point.
- Study notes:
  - Visible configuration is intentionally minimal: one feature flag, one generic processor, and the `InstrInfo` binding.
- Risks:
  - Backend-wide behavior is mostly indirect through included `.td` files, so local edits here have broad fan-out.
