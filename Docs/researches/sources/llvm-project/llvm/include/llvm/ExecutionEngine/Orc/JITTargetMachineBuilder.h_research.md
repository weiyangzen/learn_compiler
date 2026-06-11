# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITTargetMachineBuilder.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/JITTargetMachineBuilder.h`
- Purpose: mutable builder for `TargetMachine` configuration tailored to JIT use.
- Important symbols: `detectHost`, `createTargetMachine`, `getDefaultDataLayoutForTarget`, setters/getters for CPU, relocation model, code model, opt level, features, and `TargetOptions`, plus debug-only `JITTargetMachineBuilderPrinter`.
- Dependencies / integration: wraps LLVM target registration/lookup, `SubtargetFeatures`, and `TargetOptions`. `LLJITBuilder` uses it to select compilation defaults and data layout.
- Risks / study notes: comments note that `EmulatedTLS` is set true by default and can be clobbered by `setOptions`; that is easy to miss and materially changes generated code/platform behavior.
