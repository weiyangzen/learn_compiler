# Research: sources/llvm-project/clang/utils/analyzer/exploded-graph-rewriter.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/analyzer/exploded-graph-rewriter.py`
Purpose: parses Static Analyzer exploded-graph `.dot` dumps, reconstructs a typed in-memory graph, optionally trims it, and rewrites it as richer DOT/HTML. Important symbols are the deserialization model (`ProgramPoint`, `ProgramState`, `Store`, `GenericEnvironment`), traversal roles (`DotDumpVisitor`, `BasicExplorer`), and pruning helpers (`SinglePathTrimmer`, `TargetedTrimmer`); dependencies are stdlib modules plus optional `graphviz` for SVG/HTML generation. Integration role is post-processing analyzer debug output; main risks are regex-based DOT parsing fragility, Python-version/escaping sensitivity, diff logic that assumes stable frame ordering, and side effects like `os.system`/temporary-file launching.
