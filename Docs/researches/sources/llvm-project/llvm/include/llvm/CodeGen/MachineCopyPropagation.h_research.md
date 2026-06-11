# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineCopyPropagation.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCopyPropagation.h`
- Purpose: declares the new-pass-manager machine copy propagation pass.
- Important symbols: `MachineCopyPropagationPass`, constructor flag `UseCopyInstr`, `run(MachineFunction&, MachineFunctionAnalysisManager&)`, and required property `NoVRegs`.
- Dependencies/integration: depends on `MachinePassManager`; the `NoVRegs` requirement means it is post-register-allocation or otherwise only valid once virtual registers are gone.
- Risks: `UseCopyInstr` suggests target/pipeline-sensitive behavior; because the pass requires physical-register MIR, misuse earlier in the pipeline should be rejected by property checking.
- Study notes: small header, but the property contract is the key fact to retain.
