# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600ControlFlowFinalizer.cpp

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600ControlFlowFinalizer.cpp`
- Purpose: lowers R600 control-flow pseudos into hardware CF instructions, computes relative addresses, emits fetch/ALU clause records, manages loop/if stacks, and computes `CFStackSize`.
- Important symbols: `CFStack` helper with entry/sub-entry accounting and workaround logic; `R600ControlFlowFinalizer` methods `MakeFetchClause`, `MakeALUClause`, `EmitFetchClause`, `EmitALUClause`, `CounterPropagateAddr`, and the main `runOnMachineFunction`.
- Dependencies: `R600InstrInfo`, `R600RegisterInfo`, `R600MachineFunctionInfo`, subtarget generation/wavefront bug flags, hardware CF opcodes from `R600MCTargetDesc`.
- Integration role: late structural pass that turns pseudo control flow and clause grouping into the exact R600 CF instruction stream expected by the assembler/emitter.
- Risks/study notes: this is one of the most stateful files in the subset. Correctness depends on stack accounting, architecture-specific bug workarounds, clause-size assumptions, and address propagation. The pass mutates instruction order and erases pseudos aggressively.
