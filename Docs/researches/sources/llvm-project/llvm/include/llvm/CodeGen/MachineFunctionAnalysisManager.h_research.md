# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysisManager.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineFunctionAnalysisManager.h`
- Purpose: names the machine-level analysis manager type for new-PM MIR analyses.
- Important symbols: extern template for `AnalysisManager<MachineFunction>` and `using MachineFunctionAnalysisManager = AnalysisManager<MachineFunction>;`.
- Dependencies/integration: pure pass-manager plumbing over `llvm/IR/PassManager.h`.
- Risks: none in the header itself; all behavior is inherited from generic pass-manager machinery.
- Study notes: small but foundational typedef used by most new-PM MIR passes in this subset.
