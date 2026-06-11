# Research: sources/llvm-project/clang/test/Lexer/aligned-allocation.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/aligned-allocation.cpp`
Purpose: macro-presence test for `__cpp_aligned_new` under driver-injected `-faligned-alloc-unavailable`. Important symbols/config: `EXPECT_DEFINED` gate checks whether the feature-test macro is visible when aligned allocation is enabled versus suppressed on Darwin and z/OS. Dependencies/integration: frontend macro definitions must reflect driver policy, not just language mode. Risks/study notes: subtle because aligned allocation may remain semantically enabled while the feature-test macro is intentionally hidden.
