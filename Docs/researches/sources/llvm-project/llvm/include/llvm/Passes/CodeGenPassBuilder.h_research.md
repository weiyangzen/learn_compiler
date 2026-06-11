# Research: sources/llvm-project/llvm/include/llvm/Passes/CodeGenPassBuilder.h

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/Passes/CodeGenPassBuilder.h`
Purpose: constructs the new-pass-manager code generation pipeline from IR through machine code emission. Important symbols/configuration: `PassManagerWrapper`, templated `CodeGenPassBuilder<DerivedT, TargetMachineT>`, insertion helpers (`addFunctionPass`, `addMachineFunctionPass`, `flushFPMsToMPM`), target hook surface (`addPreRegAlloc`, `addInstSelector`, `addAsmPrinter`, etc.), start/stop filtering, and large default implementations for IR, ISel, regalloc, late machine optimization, and block placement stages. Dependencies: extensive codegen/analysis/pass headers, `MachinePassRegistry.def`, `TargetMachine`, `CGPassBuilderOption`, and pass instrumentation. Integration role: this is the main assembly point for target-independent codegen sequencing with target-specific override hooks. Risks/study notes: pipeline state is mutable even in `const` methods (`BeforeCallbacks`, `Started`, `AddInCGSCCOrder`); correct flushing between module/function/machine-function PMs is crucial; many hook defaults deliberately `llvm_unreachable` or return `Error`, forcing targets to implement core stages.
