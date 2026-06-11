# Research: sources/llvm-project/clang/lib/Basic/Targets/CSKY.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/CSKY.cpp`
- Purpose: Implements CSKY CPU parsing, macro emission, feature parsing, register naming, asm constraints, and minimum global alignment policy.
- Important symbols/config: `setCPU()` uses `llvm::CSKY::parseCPUArch`; `getTargetDefines()` emits generic CSKY macros, ABI version macros, chosen arch/CPU macros, endianness macro, and optional DSP/VDSP/3E3R1 feature macros; `handleTargetFeatures()` toggles boolean feature flags directly from `+feature` strings.
- Dependencies/integration: depends on LLVM CSKY parser for CPU/arch naming; header-stored `ABI`, `Arch`, and booleans drive both macro emission and `hasFeature()`.
- Risks: feature parsing has no normalization or dependency logic, so inconsistent combinations are possible unless rejected elsewhere; comments note big-endian support is not yet implemented, but macros currently hardcode little-endian.
- Study notes: pay attention to the split between `ArchName` and `CPUName`; the code intentionally emits both macro sets when they differ.
