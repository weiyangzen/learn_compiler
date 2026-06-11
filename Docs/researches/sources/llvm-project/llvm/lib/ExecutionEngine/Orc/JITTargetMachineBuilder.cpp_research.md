# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITTargetMachineBuilder.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/JITTargetMachineBuilder.cpp`
Encapsulates target-machine construction for ORC, with sensible JIT defaults (`EmulatedTLS = true`, `UseInitArray = true`) and optional host autodetection. `detectHost` fills CPU/features from `llvm::sys`, `createTargetMachine` validates that the target exists and supports JIT mode, and `addFeatures` is a convenience mutator; debug builds also get a structured printer for the builder state. Integration role is LLJIT setup and codegen configuration; study notes are that relocation/code-model defaults are intentionally deferred unless LLJIT auto-configures JITLink.
