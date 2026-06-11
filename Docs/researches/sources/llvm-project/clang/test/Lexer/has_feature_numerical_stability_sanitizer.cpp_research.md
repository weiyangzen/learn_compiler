# Research: sources/llvm-project/clang/test/Lexer/has_feature_numerical_stability_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_numerical_stability_sanitizer.cpp`
Purpose: checks `__has_feature(numerical_stability_sanitizer)` under `-fsanitize=numerical`. Important symbols/config: simple enabled/disabled declaration pair. Dependencies/integration: PP exposure of a newer sanitizer option. Risks/study notes: minimal but guards naming and wiring.
