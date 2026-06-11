# Research: sources/llvm-project/clang/test/Lexer/has_feature_thread_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_thread_sanitizer.cpp`
Purpose: checks `__has_feature(thread_sanitizer)` under `-fsanitize=thread`. Important symbols/config: `ThreadSanitizerEnabled` vs `ThreadSanitizerDisabled`. Dependencies/integration: PP exposure of TSan instrumentation state. Risks/study notes: straightforward sanity test.
