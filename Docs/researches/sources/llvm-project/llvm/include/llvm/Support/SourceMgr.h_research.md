# Research: sources/llvm-project/llvm/include/llvm/Support/SourceMgr.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SourceMgr.h`
- Purpose: source-buffer ownership, include-stack management, source-location mapping, fix-it support, and diagnostic rendering for lightweight parsers.
- Key symbols: `SourceMgr`, nested `SrcBuffer`, buffer/add/include APIs, location queries (`FindBufferContainingLoc`, `FindLineNumber`, `getLineAndColumn`, `FindLocForLineAndColumn`), diagnostics (`PrintMessage`, `GetMessage`, `PrintIncludeStack`), `SMFixIt`, and `SMDiagnostic`.
- Dependencies/integration/risk: depends on `MemoryBuffer`, `SMLoc`, refcounted VFS, and `raw_ostream`; line-offset caches are lazily built and type-specialized by buffer size. Risks: `SMLoc` values are raw pointers into managed buffers, include-resolution behavior depends on configured directories/VFS, and diagnostics can be custom-handled via a callback, so consumers must be clear about ownership and reporting flow.
