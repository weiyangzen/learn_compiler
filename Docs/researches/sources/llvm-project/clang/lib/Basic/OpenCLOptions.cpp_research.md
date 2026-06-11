# Research: sources/llvm-project/clang/lib/Basic/OpenCLOptions.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/OpenCLOptions.cpp`
- Purpose: stores OpenCL extension/feature support state, enables/disables options, and validates dependency/equivalence rules between target features and extensions. Key symbols: `OptMap`, `addSupport`, `disableAll`, `diagnoseUnsupportedFeatureDependencies`, `diagnoseFeatureExtensionDifferences`.
- Dependencies/integration: seeded from `OpenCLExtensions.def`, queried against `LangOptions`, `TargetInfo`, and `DiagnosticsEngine`; this governs what OpenCL capabilities are treated as supported/enabled in the frontend. Risks/study notes: “known”, “supported”, “enabled”, “core”, and “optional core” are distinct states, and dependency/equivalence validation is explicit for a small curated list rather than generic graph logic.
