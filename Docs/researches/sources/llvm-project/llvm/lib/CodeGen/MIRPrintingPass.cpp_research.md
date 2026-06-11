# Research: sources/llvm-project/llvm/lib/CodeGen/MIRPrintingPass.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRPrintingPass.cpp`
- Purpose: implements MIR printing passes for both pass managers. `PrintMIRPreparePass::run` prints module-level MIR scaffolding, `PrintMIRPass::run` prints one `MachineFunction`, and legacy `MIRPrintingPass` buffers per-function MIR then emits module header plus accumulated bodies in `doFinalization`.
- Important symbols: `printMIR(...)` is the core serializer; legacy pass depends on `MachineModuleInfoWrapperPass` to obtain `MachineModuleInfo`. `MIRPrintingPassID`, `INITIALIZE_PASS`, and `createPrintMIRPass` expose the legacy pass.
- Integration/risk/study notes: this file is a thin adapter around MIR serialization, with almost no transformation logic and `PreservedAnalyses::all()` / `setPreservesAll()` everywhere. The legacy path intentionally delays output ordering by appending function text into `MachineFunctions`; if pass scheduling or concurrency assumptions changed, this buffered design would matter.
