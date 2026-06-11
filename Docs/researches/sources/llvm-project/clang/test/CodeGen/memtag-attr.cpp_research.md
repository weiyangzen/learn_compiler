# Research: sources/llvm-project/clang/test/CodeGen/memtag-attr.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memtag-attr.cpp`
Purpose: verifies function-level `sanitize_memtag` attribute emission and opt-out. Key symbols/config: AArch64 target, `-fsanitize=memtag-stack` or `-fsanitize=memtag`, `HasSanitizeMemTag`, and `__attribute__((no_sanitize("memtag")))`; integration role is frontend function-attribute propagation coverage for MemTag; study note is the negative test proves opt-out strips the function attr even when MemTag is globally enabled.
