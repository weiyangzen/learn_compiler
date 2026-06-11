# Research: sources/llvm-project/clang/include/clang/Basic/Features.def

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Features.def`
- Purpose: master X-macro database for `__has_feature` and `__has_extension` support.
- Important symbols/configuration: entries map feature names to predicates over `LangOpts` and `PP`; covers sanitizers, Objective-C, C/C++ language features, target capabilities, pointer authentication, HLSL/CUDA/HIP/OpenCL-related items, and Clang-specific extensions.
- Dependencies: includers must define `FEATURE` and/or `EXTENSION`; predicates assume `const LangOptions &LangOpts` and `const Preprocessor &PP` are in scope. Uses `SanitizerKind`, target triple checks, calling convention checks, etc.
- Integration role: central source of truth for front-end feature-query behavior exposed to user code; this directly affects preprocessor conditionals and compatibility surface.
- Risks: predicates are executable logic, not simple flags. Small edits can change source-compatibility behavior. Backward-compatibility notes in comments matter because many identifiers no longer strictly match “feature vs extension”.
- Study notes: useful to read in clusters: sanitizer exposure, language-standard gates, target/platform-specific features, then extension fallbacks for non-native modes.
