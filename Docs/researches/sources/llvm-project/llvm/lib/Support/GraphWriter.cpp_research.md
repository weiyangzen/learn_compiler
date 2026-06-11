# Research: sources/llvm-project/llvm/lib/Support/GraphWriter.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/GraphWriter.cpp`
- Purpose/integration: support routines for emitting/launching graph visualizations, including temp filename creation and viewer discovery.
- Key symbols/deps/risks/study notes: `DOT::EscapeString()` escapes Graphviz-sensitive label text; `createGraphFilename()` sanitizes names and uses `createTemporaryFile`; `DisplayGraph()` tries OS viewers (`open`, `xdg-open`, Graphviz app, `xdot`, PostScript/PDF generator+viewer, `dotty`) via `GraphSession::TryFindProgram()` and `ExecGraphViewer()`. Behavior is heavily platform/config dependent; failures are reported to `errs()`, background mode exists only on Apple via a hidden command-line option.
