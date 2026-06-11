# Research: sources/llvm-project/clang/test/Lexer/has_feature_realtime_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_realtime_sanitizer.cpp`
Purpose: verifies `__has_feature(realtime_sanitizer)` under `-fsanitize=realtime`. Important symbols/config: one enabled branch and one disabled branch. Dependencies/integration: same PP feature plumbing pattern as other sanitizer tests. Risks/study notes: likely catches omissions when adding new sanitizer flags.
