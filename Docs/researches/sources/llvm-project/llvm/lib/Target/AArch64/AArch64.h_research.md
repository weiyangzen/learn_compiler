# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64.h

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64.h`
- Purpose: top-level AArch64 backend interface header declaring pass factory functions, pass initialization hooks, and new-pass-manager pass classes.
- Important symbols/configuration: declares legacy `FunctionPass`/`ModulePass` creators plus NPM `run(...)` pass types; several passes own rule-config objects via `std::unique_ptr` (`AArch64O0PreLegalizerCombinerPass`, `AArch64PreLegalizerCombinerPass`, `AArch64PostLegalizerLoweringPass`); `AArch64PostLegalizerLoweringPass::getRequiredProperties()` requires legalized machine IR; `AArch64SIMDInstrOptPass` keeps per-pass maps for optimization state.
- Dependencies: includes MC target desc/base info, machine-function analysis headers, pass infrastructure, target machine types, and standard containers.
- Integration role: this is the backend’s shared declaration hub used across target machine construction, pass registration, and pass pipeline assembly for AArch64.
- Risks: header mixes legacy and NPM APIs, so pipeline code must pick the correct entrypoints; many declarations rely on out-of-line definitions elsewhere, so this file is interface-heavy but not behavior-revealing by itself.
- Study notes: use this file as the index of AArch64 pass surface area; mapping a pass name here to its `.cpp` implementation is the fastest way to explore the backend.
