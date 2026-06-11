# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.h

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIShrinkInstructions.h`
- Purpose: Declares the new pass-manager entrypoint `SIShrinkInstructionsPass`.
- Important symbols/configuration: `SIShrinkInstructionsPass` inherits `OptionalPassInfoMixin` and exposes `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies: Only `llvm/CodeGen/MachinePassManager.h` is needed here.
- Integration role: This is the PM-facing declaration paired with the implementation in the `.cpp`; legacy pass plumbing remains in the `.cpp`.
- Risks and study notes: Header is intentionally minimal. Any behavior details, preserved analyses, and legacy factory APIs are only visible in the implementation file.
