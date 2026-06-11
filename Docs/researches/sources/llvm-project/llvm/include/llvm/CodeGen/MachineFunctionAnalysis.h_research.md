# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysis.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysis.h`
- Purpose: declares the IR-level analysis that creates and owns a `MachineFunction` for a given `Function` under the new pass manager.
- Important symbols: `MachineFunctionAnalysis`, stored `TargetMachine*`, nested `Result` holding `std::unique_ptr<MachineFunction>`, `Result::invalidate`, `run(Function&, FunctionAnalysisManager&)`, and `FreeMachineFunctionPass`.
- Dependencies/integration: bridges IR pass manager to MIR by constructing `MachineFunction` from `Function`; users are told they must explicitly invalidate to release it.
- Risks: the comment makes lifetime explicit: MIR is not automatically discarded unless invalidated; stale `MachineFunction` retention can matter for memory usage and invalid analysis reuse.
- Study notes: this header explains how MIR becomes a pass-manager analysis result rather than an ad hoc side structure.
