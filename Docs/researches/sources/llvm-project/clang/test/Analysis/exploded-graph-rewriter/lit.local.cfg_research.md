# Research: sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/lit.local.cfg

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/lit.local.cfg`
- Purpose: local lit configuration for exploded-graph-rewriter tests.
- Important symbols: sets `config.test_format`, adds `%exploded_graph_rewriter` substitution pointing at `utils/analyzer/exploded-graph-rewriter.py`, and allows `.dot` suffixes.
- Integration/risk notes: this file wires the test harness; failures here would break the whole subdirectory’s custom command resolution.
