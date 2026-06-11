# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600AsmPrinter.h`
- Purpose: declares the R600 assembly printer class.
- Important symbols: overrides `runOnMachineFunction`, `emitInstruction`, `lowerConstant`, and private `EmitProgramInfoR600`.
- Dependencies: `llvm/CodeGen/AsmPrinter.h`.
- Integration role: interface binding between generic asm-printer infrastructure and R600-specific emission rules, including custom constant lowering for `addrspacecast`.
- Risks/study notes: comments note that `emitInstruction` is implemented elsewhere (`AMDGPUMCInstLower.cpp`), so behavior is split across files.
