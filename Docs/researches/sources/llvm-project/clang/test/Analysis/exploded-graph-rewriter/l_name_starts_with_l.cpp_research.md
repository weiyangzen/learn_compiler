# Research: sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/l_name_starts_with_l.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/l_name_starts_with_l.cpp`
- Purpose: regression for dot/rewriter handling of `\l`-like sequences in file names and string literals.
- Important symbols: `__FILE__`, `"string\\literal"`, filename intentionally starts with `l`.
- Integration/risk notes: protects against GraphViz/HTML escaping bugs where `\l` is interpreted as left-justified line breaks.
