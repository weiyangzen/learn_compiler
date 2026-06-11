# Research: sources/llvm-project/clang/test/Lexer/has_feature_coverage_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_coverage_sanitizer.cpp`
Purpose: checks `__has_feature(coverage_sanitizer)` under various `-fsanitize-coverage` options. Important symbols/config: any listed coverage mode should flip the feature to enabled. Dependencies/integration: sanitizer-coverage instrumentation is surfaced as a PP feature. Risks/study notes: coarse-grained feature; it does not distinguish individual coverage modes.
