# Research: sources/llvm-project/llvm/include/llvm/CodeGen/XRayInstrumentation.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/XRayInstrumentation.h`
Purpose: declares the machine-level XRay instrumentation pass. Important symbols/configuration: `XRayInstrumentationPass::run(MachineFunction &, MachineFunctionAnalysisManager &)`. Dependencies are machine pass-manager types only. Integration role: late MIR instrumentation hook for XRay function entry/exit sled emission or related backend prep. Risks/study notes: header only exposes the pass boundary; actual policy and target restrictions are elsewhere.
