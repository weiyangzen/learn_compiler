# Research: sources/llvm-project/clang/lib/Frontend/DependencyGraph.cpp

Source group: `group-004916-d5e2e5872ad4`
Grouped report: `Docs/researches/groups/group-004916-d5e2e5872ad4_research.md`

## `sources/llvm-project/clang/lib/Frontend/DependencyGraph.cpp`
- Purpose: emits a DOT-format include/embed dependency graph for visualization tools like GraphViz.
- Important symbols: `DependencyGraphCallback` is a `PPCallbacks` implementation storing `Dependencies` as `DenseMap<FileEntryRef, SmallVector<FileEntryRef, 2>>` and `AllFiles` as a `SetVector<FileEntryRef>`; `AttachDependencyGraphGen` wires it into the preprocessor.
- Captured edges: `InclusionDirective` and `EmbedDirective` both add an edge from the file containing the directive to the resolved referenced file; unresolved files are ignored.
- Output behavior: `OutputGraphFile` writes `digraph "dependencies"` with stable node ids derived from `FileEntry::getUID()`, box-shaped labels, and edge statements. Node labels strip a leading `SysRoot` prefix and escape text with `llvm::DOT::EscapeString`.
- Dependencies: relies on `Preprocessor`, `SourceManager`, `FileManager`, `PPCallbacks`, LLVM `SetVector`, GraphWriter DOT helpers, and frontend diagnostics for output-file errors.
- Integration role: purely observational frontend tooling; unlike `DependencyFile.cpp`, this is for human-facing graph inspection rather than build-system dependency tracking.
- Risks: graph includes duplicate edges if the same include/embed is seen repeatedly from one source file; unresolved includes are invisible; path trimming is a simple `consume_front(SysRoot)` string operation, so mismatched formatting can leave labels untrimmed.
- Study notes: this file is intentionally narrow. The useful reading path is callback capture, source-file resolution via `SourceManager`, then DOT serialization.
