# Research: sources/llvm-project/clang/test/CodeGen/neon-immediate-ubsan.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/neon-immediate-ubsan.c`
Purpose: verifies that NEON builtins with immediate operands still receive literal immediates in IR when UBSan overflow instrumentation is enabled.  
Important symbols/configuration: `vqrshrn_n_s64(a, 0 + 1)` is the key case; AArch64 expects scalar immediate `i32 1`, Armv7 expects the encoded splat form used by that backend intrinsic.  
Dependencies/integration: depends on `-fsanitize=signed-integer-overflow` not rewriting the immediate expression into overflow-check IR that would break builtin matching.  
Risks/study notes: this guards a specific frontend bug class where constant-expression immediates stop being recognized after sanitizer insertion.
