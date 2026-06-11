# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Debugify.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Debugify.h`
- Purpose: framework for injecting synthetic debug info or checking preservation of original debug info around passes.
- Important symbols/config: `DebugInfoPerPass`, `DebugifyMode`, metadata apply/strip/collect/check functions, legacy pass constructors, new-PM passes (`NewPMDebugifyPass`, `NewPMCheckDebugifyPass`), statistics structs/maps, and instrumentation wrappers (`DebugifyEachInstrumentation`, `DebugifyCustomPassManager`).
- Dependencies/integration: bridges legacy and new PM, pass instrumentation callbacks, bitcode/printer pass exclusion, DI builders, module/function scope.
- Risks/study notes: synthetic and original-debug-info modes have different state plumbing; custom pass manager wraps most passes automatically except immutable/printing/bitcode writer passes, so pipeline composition can change behavior substantially.
