# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.cpp

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.cpp`
- Purpose: implements a self-contained HTML logger for visualizing CFG traversal, per-point analysis state, and value/storage models.
- Important symbols: `ModelDumper`, `HTMLLogger` class, `recordState`, `writeCode`, `writeCFG`, `buildCFGDot`, `renderSVG`, `Logger::html`.
- Dependencies: uses `AdornedCFG`, `Logger`, `TypeErasedDataflowAnalysis`, `Environment`, JSON support, embedded assets from `HTMLLogger.inc`, and external Graphviz `dot`.
- Integration role: captures block iterations, convergence markers, per-element state dumps, source-to-CFG token overlays, and built-in lattice dumps into an HTML+JSON bundle for postmortem analysis.
- Risks/study notes: `recordState()` only surfaces the immediately preceding expression’s built-in model, so it is intentionally partial. `writeCode()` relies on source ranges and raw encoding arithmetic, which is fragile around macros/range normalization. `renderSVG()` shells out to `dot`, so availability and subprocess errors directly affect output.
