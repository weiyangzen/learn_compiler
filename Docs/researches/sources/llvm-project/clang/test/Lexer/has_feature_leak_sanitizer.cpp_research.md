# Research: sources/llvm-project/clang/test/Lexer/has_feature_leak_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_leak_sanitizer.cpp`
Purpose: checks `__has_feature(leak_sanitizer)` under `-fsanitize=leak`. Important symbols/config: switches between `LeakSanitizerEnabled` and `LeakSanitizerDisabled`. Dependencies/integration: PP exposure of LeakSanitizer configuration. Risks/study notes: straightforward single-feature probe.
