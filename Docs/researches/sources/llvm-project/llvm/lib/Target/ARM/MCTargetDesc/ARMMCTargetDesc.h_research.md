# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.h

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.h`
- Purpose: public declarations for the ARM MC target-description layer plus generated enum exposure for registers, instructions, and subtarget features.
- Important APIs: `ARM_MC::ParseARMTriple`, `initLLVMToCVRegMapping`, `isPredicated`, `isCPSRDefined`, `evaluateBranchTarget`, `createARMMCSubtargetInfo`, object-writer/streamer/backend/code-emitter factories, and Mach-O relocation-info creation.
- Inline utility: `ARM_MC::isLDMBaseRegInList` is a small generic helper for checking whether the base register appears in an LDM-style operand list.
- ARM-specific metadata: defines target operand types `OPERAND_VPRED_R` / `OPERAND_VPRED_N` and `ARM::isVpred`, plus `ARM::isCDECoproc`.
- Dependencies: only lightweight MC and support headers here, but it includes generated `ARMGen*Info.inc` at the end to publish symbolic enums.
- Integration role: shared contract between implementation files in `MCTargetDesc` and external consumers of ARM MC functionality.
- Risks: because it exposes generated enums/macros and low-level factories, small signature changes ripple broadly. Header ordering matters due to generated includes and macro-based declarations.
- Study notes: use this as the index of ARM MC entry points. If a symbol is implemented elsewhere in this subset, it is probably declared here first.
