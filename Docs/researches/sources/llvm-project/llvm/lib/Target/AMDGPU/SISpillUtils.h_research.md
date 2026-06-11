# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.h

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISpillUtils.h`
- Purpose: Declaration for the spill-debug cleanup helper.
- Important symbols/configuration: Forward declares `BitVector`, `MachineBasicBlock`, `MachineFrameInfo`, and declares `clearDebugInfoForSpillFIs`.
- Dependencies: Kept light via forward declarations.
- Integration role: Shared declaration for backend code that needs to scrub dead spill frame indices from debug-value instructions.
- Risks and study notes: No policy lives here beyond the API contract; semantics are defined entirely in the `.cpp`.
