# Research: sources/llvm-project/clang/test/Lexer/has_feature_memtag.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_memtag.cpp`
Purpose: feature-macro test for stack and heap memtag sanitizers. Important symbols/config: queries `memtag_stack` and `memtag_heap` separately; combined `-fsanitize=memtag` on an AArch64 memtag-capable target should enable both. Dependencies/integration: reflects target capability plus sanitizer mode. Risks/study notes: split feature bits matter because stack-only and heap-only modes exist.
