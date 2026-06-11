# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/AnalyzerHelpFlags.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/AnalyzerHelpFlags.cpp`
Purpose: prints analyzer checker/config help for frontend flags. Important symbols: `printCheckerHelp`, `printEnabledCheckerList`, `printCheckerConfigList`, `printAnalyzerConfigList`; the last one expands `AnalyzerOptions.def` macros into sorted printable entries. Dependencies/integration: constructs lightweight `CheckerManager`s from `CompilerInstance` options to query registry data; this is CLI/help plumbing rather than analysis logic. Risks/study notes: the config help text explicitly warns these options are developer-facing and potentially destabilizing; hidden/default typing comes from macro tables, so changes there automatically alter user-visible help.
