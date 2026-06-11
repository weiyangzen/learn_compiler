# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.h

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.h`
- Purpose: Declares the new pass-manager wrapper `SIWholeQuadModePass`.
- Important symbols/configuration: `run(MachineFunction &, MachineFunctionAnalysisManager &)` and `getClearedProperties()` clearing `MachineFunctionProperties::IsSSA`.
- Dependencies: `llvm/CodeGen/MachinePassManager.h`.
- Integration role: New-PM surface for the WQM lowering implementation; the legacy pass class and initialization live in the `.cpp`.
- Risks and study notes: The `IsSSA` clearing is important context: the pass may split blocks and lower pseudos in ways that invalidate machine SSA form.
