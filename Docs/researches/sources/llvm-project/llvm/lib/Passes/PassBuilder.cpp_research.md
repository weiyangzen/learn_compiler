# Research: sources/llvm-project/llvm/lib/Passes/PassBuilder.cpp

Source group: `group-006373-f4d78ad2b294`
Grouped report: `Docs/researches/groups/group-006373-f4d78ad2b294_research.md`

## `sources/llvm-project/llvm/lib/Passes/PassBuilder.cpp`
- Purpose: implements the new pass manager’s pass registration, pipeline parsing, pass-name classification, parameter parsing, analysis cross-registration, and pass-name enumeration.
- Important symbols: global `PrintPipelinePasses`; analysis keys for no-op analyses; test-only passes like `TriggerCrash*`, `TriggerVerifierErrorPass`, and `RequireAllMachineFunctionPropertiesPass`; `PassBuilder` constructor registers pass-name callbacks from `PassRegistry.def` and `MachinePassRegistry.def`.
- Parameter/config parsing: many `parse*Options` helpers map textual `<...>` pipeline parameters into strongly typed option structs for passes such as `LoopUnroll`, `SimplifyCFG`, `InstCombine`, sanitizers, `GlobalMerge`, `BoundsChecking`, `RegAllocFast`, `FatLTO`, and others; invalid params consistently return `StringError`.
- Pipeline parsing flow: `parsePipelineText` tokenizes nested `name(...)` syntax; `is*PassName` helpers infer pipeline layer; `parseModulePass`/`parseCGSCCPass`/`parseFunctionPass`/`parseLoopPass`/`parseMachinePass` expand registry macros, build adaptors, and emit detailed errors for invalid nesting or unknown names.
- Analysis integration: `register*Analyses` populates analysis managers, with special handling for `TargetMachine`-constructible analyses and default AA; `crossRegisterProxies` wires `Module`, `CGSCC`, `Function`, `Loop`, and optional `MachineFunction` analysis managers together.
- Dependencies: extremely broad across LLVM analyses, transforms, codegen, IR, instrumentation, target machine interfaces, command-line support, and registry `.def` files.
- Risks: this file is macro-heavy and registry-driven, so behavior changes can come from `.def` edits rather than local code; many passes conditionally require `TargetMachine`; top-level pipeline inference is permissive but can mislead debugging when a name is recognized at an unexpected level.
- Study notes: treat this as the control plane for textual pass pipelines. For research, follow three threads separately: pass/analysis registration, pipeline syntax parsing, and per-pass parameter parsers.
