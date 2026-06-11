# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUIGroupLP.h

Source group: `group-006432-52a15ba000cb`
Grouped report: `Docs/researches/groups/group-006432-52a15ba000cb_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUIGroupLP.h`
- Purpose: declares the public scheduler-mutation API and the small ABI shared with pseudo-instruction producers.
- Important symbols: `AMDGPU::SchedulingPhase` encodes which scheduling pass is invoking the mutation; `IGLPStrategyID` defines the immediate values used by `IGLP_OPT` pseudo instructions.
- The factory `createIGroupLPDAGMutation(AMDGPU::SchedulingPhase)` is the sole external entry point into the large mutation framework implemented in the `.cpp`.
- Study note: this header is effectively the control-plane contract between instruction selection/pseudo emission and the scheduler mutation logic.
