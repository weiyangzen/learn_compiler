# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.cpp

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.cpp`
- Purpose: Small utility for sanitizing debug info after spill frame indices become invalid.
- Important symbols/configuration: `clearDebugInfoForSpillFIs(MachineFrameInfo &, MachineBasicBlock &, const BitVector &)` scans `isDebugValue()` instructions and replaces matching spill frame-index operands with a null `Register()`.
- Dependencies: Uses `MachineFrameInfo`, `MachineBasicBlock`, and `BitVector`.
- Integration role: Helper for spill/reload or frame-object cleanup code in AMDGPU backend passes; it only touches debug operands and ignores fixed frame objects.
- Risks: The file’s own `FIXME` says this loses precision by dropping the frame index instead of rebuilding a correct value/`DIExpression`. That means debug info remains valid enough not to reference dead FIs, but may become less informative.
- Study notes: This is deliberately narrow: no CFG changes, no non-debug mutation, and no attempt to recover alternate variable locations.
