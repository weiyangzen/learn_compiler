# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiMachineFunctionInfo.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiMachineFunctionInfo.h`
Purpose: stores Lanai-specific per-`MachineFunction` state. Important symbols: `SRetReturnReg`, `GlobalBaseReg` comment-only field, `VarArgsFrameIndex`, plus getters/setters and `clone`. Dependencies/integration: used by lowering for sret returns and `va_start`; allocated by target machine. Risks/study notes: `GlobalBaseReg` is declared but unused in this subset, suggesting incomplete PIC support or dead state; constructor only initializes `VarArgsFrameIndex`, so register fields rely on default `Register` zero-initialization semantics.
