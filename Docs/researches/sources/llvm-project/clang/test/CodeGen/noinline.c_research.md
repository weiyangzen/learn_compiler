# Research: sources/llvm-project/clang/test/CodeGen/noinline.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/noinline.c`
Purpose: verifies `-fno-inline`/`-fno-inline-functions` inhibit normal inlining but still honor `always_inline`.  
Important symbols/configuration: `dont_inline_me`, `inline_me`, volatile pointer `pa`, and `foo`; checks lack of `inlinehint`, presence of call to `dont_inline_me`, and absence of call to `inline_me`.  
Dependencies/integration: frontend/optimizer coordination for inlining policy and attribute precedence.  
Risks/study notes: a clean example of command-line policy overridden by `__always_inline__`.
