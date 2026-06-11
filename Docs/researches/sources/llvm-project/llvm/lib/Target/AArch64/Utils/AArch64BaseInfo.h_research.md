# Research: sources/llvm-project/llvm/lib/Target/AArch64/Utils/AArch64BaseInfo.h

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Utils/AArch64BaseInfo.h`
Purpose: central AArch64 utility header for register mapping helpers, condition-code logic, system-operand metadata types, SVE predicate helpers, target operand flags, PAC helpers, and architectural constants shared across backend/MC layers. Important symbols include `getWRegFromXReg` / `getXRegFromWReg`, `atomicBarrierDroppedOnZero`, `CheckFixedPointOperandConstant`, `AArch64CC`, `SysAlias` families, `getNumElementsFromSVEPredPattern`, `TailFoldingOpts`, `AArch64II::TOF`, PAC conversion helpers, and `AArch64::SVEBitsPerBlock`; it depends heavily on `AArch64MCTargetDesc.h`, `SubtargetFeature.h`, and `AArch64GenSystemOperands.inc`. Integration/risk/study notes: this file mixes hand-written switches with generated tables, so sync risk is mostly around manual register/flag mappings and feature predicates rather than the table-driven operand lists.
