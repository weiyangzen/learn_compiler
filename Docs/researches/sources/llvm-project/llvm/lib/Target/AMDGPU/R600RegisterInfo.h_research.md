# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.h

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600RegisterInfo.h`
Purpose: declares the R600 register info interface. Important symbols: final `R600RegisterInfo`, overrides for reserved regs, callee-saved regs, frame register, frame-index elimination, liveness policy `trackLivenessAfterRegAlloc() = false`, plus helpers for hardware channel/index and structurizer regclass lookup. Integration/risk: the explicit “no liveness after RA” stance matters because other files comment about late-pass liveness limitations.
