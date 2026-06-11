# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_final_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_final_messages.cpp`
Negative test for `final(...)` on `masked taskloop`. It covers missing parentheses, empty expressions, duplicate `final`, non-value names like `S1`, malformed tokens, and arbitrary scalar expressions that are still accepted when syntactically valid. The file is sema/parser focused; risk is diagnostic churn because clause parsing is intentionally exhaustive and closely tied to exact wording.
