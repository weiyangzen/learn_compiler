# Research: sources/llvm-project/llvm/include/llvm/ProfileData/PGOCtxProfReader.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/PGOCtxProfReader.h`
- Purpose: declares the reader and mutable in-memory tree model for contextual PGO profiles stored as LLVM bitstreams.
- Important symbols: `PGOCtxProfContext` stores `GUID`, counter vector, optional root entry count, optional flat-profile residue (`Unhandled`), and nested callsite->target maps; intrusive-list helper `internal::IndexNode`; `PGOCtxProfile` bundles contextual and flat profiles; `PGOCtxProfileReader` parses blocks/records and returns `PGOCtxProfile`; `convertCtxProfToYaml`.
- Dependencies/config: depends on `BitstreamReader`, `PGOCtxProfWriter.h` block/record IDs, `GlobalValue::GUID`, and STL `map`.
- Integration role: reader-side counterpart for contextual iFDO profiles, providing a tree suitable for later IPO mutation/inlining-aware consumption.
- Risks: context tree structure is encoded via nested bitstream blocks, so parser must tolerate unknown/optional records carefully; intrusive `IndexNode` move/destruct semantics are subtle and intentionally manage per-function preorder indexes.
- Study notes: `PGOCtxProfContext` is the core data structure; pay attention to `RootEntryCount`/`Unhandled` invariants and the `getOrEmplace`/`ingest*` APIs for tree mutation.
