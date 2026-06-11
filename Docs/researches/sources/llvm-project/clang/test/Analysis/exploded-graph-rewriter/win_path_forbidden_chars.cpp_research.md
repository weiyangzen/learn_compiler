# Research: sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/win_path_forbidden_chars.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/win_path_forbidden_chars.cpp`
- Purpose: Windows-specific regression for path sanitization in rewriter input.
- Important symbols: `__FILE__`, verbose rewriter invocation, expected `"file": "scratch space"`.
- Integration/risk notes: ensures angle brackets from synthesized locations do not surface as forbidden Windows path characters during output handling.
