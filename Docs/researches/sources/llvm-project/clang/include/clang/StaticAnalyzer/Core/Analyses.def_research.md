# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Analyses.def

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/Analyses.def`
- Purpose: Macro-driven registry of analyzer backends and modes: constraint managers, diagnostic output formats, purge modes, and function inlining modes.
- Important symbols/configuration: `ANALYSIS_CONSTRAINTS`, `ANALYSIS_DIAGNOSTICS`, `ANALYSIS_PURGE`, `ANALYSIS_INLINING_MODE`. Entries include `RangeConstraints`, `Z3Constraints`, `HTML`, `PLIST`, `SARIF`, `TEXT`, `PurgeStmt`, `PurgeBlock`, `PurgeNone`, `All`, `NoRedundancy`.
- Integration role: Included by `AnalyzerOptions.h` to generate enums; likely also used in implementation files to generate flag parsing / factory dispatch.
- Dependencies: Relies on includer-defined macros; this is metadata only.
- Risks: Typos here propagate into enum values, command-line flags, and factory binding. The Z3 entry’s description contains a typo (“contraint”), which is user-visible metadata.
- Study notes: This is a standard LLVM `.def` pattern: one file, many inclusion contexts, no standalone declarations beyond macro invocations.
