# Research: sources/llvm-project/clang/test/CodeGen/nsan-basic.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nsan-basic.c`
Purpose: confirms `-fsanitize=numerical` marks functions with `sanitize_numerical_stability`.  
Important symbols/configuration: trivial `add(float,float)`.  
Dependencies/integration: sanitizer option to function attribute emission.  
Risks/study notes: minimal coverage; does not inspect inserted instrumentation, only attribute tagging.
