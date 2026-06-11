# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GSIStreamBuilder.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/GSIStreamBuilder.h`
Purpose: builds the publics/globals hash streams and shared record stream used by PDB symbol indices. Important symbols: `GSIStreamBuilder`, stream-index accessors, public/global symbol accumulation APIs, dedup set `GlobalsSeen`, commit/finalize methods, and compact `BulkPublic` optimized for bulk sorting/serialization. Dependencies/integration: works with `MSFBuilder`, CodeView symbol records, and GSI hash structures to produce the PDB’s name-based symbol lookup streams. Risks/study notes: public/global hashing and bucket finalization are layout-critical; globals deduplication only applies to some record classes, so callers must know which symbols are safe to coalesce.
