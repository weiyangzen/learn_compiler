# Research: sources/llvm-project/clang/lib/Basic/Targets/AArch64.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AArch64.cpp`
- Purpose: Implements `AArch64TargetInfo` behavior for Clang front-end target modeling: ABI defaults, macro emission, feature parsing, builtin registration, asm constraints, register naming, and OS-specific AArch64 variants.
- Important symbols/config: builtin shard tables for NEON/FP16/SVE/SME/AArch64; constructor initializes type/align rules, address-space map, FP/half support, `MCountName`, ACLE type exposure, C++ ABI, and atomic/vector limits; `getTargetDefines()` emits the large ACLE/feature macro surface; `handleTargetFeatures()` maps `+feature/-feature` strings into many `Has*` flags and `FPU` mode bits.
- Dependencies/integration: relies heavily on LLVM target parsers (`llvm::AArch64`, `llvm::ARM`) for CPU/arch/branch-protection/FMV parsing; consumes generated builtin tables from `.inc`/`.def` files; integrates with Clang `LangOptions`, `TargetOptions`, diagnostics, inline asm validation, and per-OS subclasses (`WindowsARM64TargetInfo`, `DarwinAArch64TargetInfo`, etc.).
- Risks: feature state is manually normalized in a long imperative parser, so dependency bugs or stale feature interactions are easy to introduce; `getTargetDefinesARMV8x/V9x` chains require maintenance as new architecture revisions appear; macro emission and `hasFeature` lookup must stay consistent with backend/legalizer expectations.
- Study notes: trace flow as `TargetOptions.FeaturesAsWritten` -> `handleTargetFeatures()` -> `computeFeatureLookup()` / `getTargetDefines()`; note special cases for Arm64EC, pointer authentication / BTI / GCS, SVE/SME vscale range inference, and reserved register validation.
