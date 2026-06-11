# Research: sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.cpp`
- Purpose: Implements WebAssembly target feature plumbing: builtin registration, ABI selection, CPU validation, macro emission, feature implication handling, and language-option adjustment.
- Important symbols/configuration: `ValidCPUNames` is a small fixed list (`mvp`, `generic`, `lime1`, `bleeding-edge`); `hasFeature()` exposes a large boolean surface; `initFeatureMap()` seeds CPU defaults; `handleTargetFeatures()` parses `+/-feature` strings and enforces implications like `gc -> reference-types`, `bulk-memory -> bulk-memory-opt`, `reference-types -> call-indirect-overlong`.
- Dependencies/integration: Uses `TargetInfo` feature hooks, `MacroBuilder`, diagnostics, and `BuiltinsWebAssembly.def`; `adjust()` disables thread-related language options if atomics or bulk-memory support is unavailable.
- Risks/study notes: Feature interactions are policy-heavy and frontend-visible; `SIMDLevel` is ordered and manipulated separately from booleans; comments note some features intentionally have no predefined macro, so macro presence is not a full feature oracle.
