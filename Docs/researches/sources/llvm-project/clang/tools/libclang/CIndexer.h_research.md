# Research: sources/llvm-project/clang/tools/libclang/CIndexer.h

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexer.h`
- Purpose: declares the internal libclang indexer configuration object and shared utility entry points.
- Important symbols: `CIndexer` fields for global opts/resource paths/preamble storage/invocation emission, `LibclangInvocationReporter`, `RunSafely`, `setThreadBackgroundPriority`, `PrintLibclangResourceUsage`, and `cxindex` macro helper declarations.
- Dependencies: public `clang-c/Index.h`, `PCHContainerOperations`, LLVM function refs, crash recovery forward declarations.
- Integration role: acts as shared state hung off `CXTranslationUnit`/index objects and as the declaration hub for cross-file libclang runtime utilities.
- Risks: this is a broad coupling point; many subsystems depend on these declarations, so ABI-invisible but source-visible changes ripple widely; resource and preamble storage settings influence parse/completion behavior globally per indexer.
- Study notes: pair this with `CIndexer.cpp` for implemented behavior and with callers like `CIndexCodeCompletion.cpp` for how opts are consumed.
