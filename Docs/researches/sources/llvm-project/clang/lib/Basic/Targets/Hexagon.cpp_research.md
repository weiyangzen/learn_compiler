# Research: sources/llvm-project/clang/lib/Basic/Targets/Hexagon.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Hexagon.cpp`
- Purpose: Implements Hexagon macro emission, feature-map initialization, feature handling, register sets, builtin registration, and CPU suffix/revision helpers.
- Important symbols/config: `getTargetDefines()` emits `__hexagon__`, CPU-generation macros, HVX macros (`__HVX__`, `__HVX_ARCH__`, `__HVX_LENGTH__`, deprecated `__HVXDBL__`), audio/tiny-core related macros, physical slot count, and atomic CAS macros; `handleTargetFeatures()` records HVX width/version, long-calls, IEEE FP, audio, and derives half/bfloat16 support from CPU generation.
- Dependencies/integration: generated builtins come from `BuiltinsHexagon.inc` with both normal and `__builtin_HEXAGON_` prefixed info shards; CPU validation is table-like via `Suffixes[]`; feature map prep seeds CPU-derived features before delegating to `TargetInfo`.
- Risks: CPU comparisons such as `CPU.compare("hexagonv68") >= 0` are lexicographic, so correctness depends on controlled naming; HVX macro emission depends on both CPU and feature flags and could drift from backend reality if naming expands.
- Study notes: CPU helpers `getHexagonCPURev()` and `getHexagonCPUSuffix()` are the key utilities for cross-checking generation-specific logic; inspect them before changing any version gate.
