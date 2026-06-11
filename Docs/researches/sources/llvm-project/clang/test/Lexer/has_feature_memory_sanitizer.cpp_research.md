# Research: sources/llvm-project/clang/test/Lexer/has_feature_memory_sanitizer.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_memory_sanitizer.cpp`
Purpose: verifies `__has_feature(memory_sanitizer)` under normal and kernel MemorySanitizer modes. Important symbols/config: `-fsanitize=memory` and `-fsanitize=kernel-memory` should both enable it. Dependencies/integration: PP feature maps multiple sanitizer spellings to one capability query. Risks/study notes: distinguishes MSan from other sanitizers with similar driver surfaces.
