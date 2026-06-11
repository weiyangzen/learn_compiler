# Research: sources/llvm-project/llvm/lib/TableGen/Parser.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/TableGen/Parser.cpp`
- Purpose: adapter API exposing TableGen parsing as `TableGenParseFile(SourceMgr&, RecordKeeper&)`.
- Important symbols: `llvm::TableGenParseFile`, which temporarily moves buffers and settings from a caller-provided `SourceMgr` into the global `SrcMgr`, runs `TGParser`, then restores buffers back.
- Dependencies: `TGParser`, global `SrcMgr` from TableGen error handling, `RecordKeeper`, `MemoryBuffer`, and VFS support.
- Integration role: library-facing parse entry point for callers that already manage a `SourceMgr`, while preserving current TableGen diagnostic behavior that still depends on global state.
- Risks/study notes: the comment calls this a hack explicitly. The function’s correctness depends on faithfully copying include dirs, VFS, and diagnostic handlers into the global manager and then reclaiming buffers afterward; this global-state coupling is the main architectural constraint.
