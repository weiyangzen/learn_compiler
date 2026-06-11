# Research: sources/llvm-project/llvm/lib/ExecutionEngine/TargetSelect.cpp

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/TargetSelect.cpp`
- Purpose: target-selection logic used by `EngineBuilder` to choose a `TargetMachine` for the execution engine.
- Important symbols/configuration: `EngineBuilder::selectTarget()` overloads; uses module triple when not interpreting; accepts `-march`, `-mcpu`, and `-mattr` style parameters; propagates `EmulatedTLS`.
- Dependencies: `ExecutionEngine`, `Module`, `TargetRegistry`, `TargetMachine`, host triple utilities, `SubtargetFeatures`.
- Integration role: bridges high-level execution-engine configuration to backend target creation before JIT compilation or object emission.
- Risks: triple rewriting is partial: if `-march` names a backend but does not map to a known `Triple::ArchType`, the original/host triple survives. Error reporting is string-based and only active when `ErrorStr` is set.
- Study notes: this file is small but important context for why `RuntimeDyld` sees a particular `Triple::ArchType`; it packages user feature selections into the backend-facing `FeaturesStr`.
