# Research: sources/llvm-project/llvm/include/llvm/Support/HashingOutputBackend.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/HashingOutputBackend.h`
Purpose: virtual output backend that does not persist files; it hashes emitted output content and records per-path hashes, useful for determinism checks.

Important symbols/configuration: `HashingStream<HasherT>` is a `raw_pwrite_stream` backed by an in-memory `SmallVector<char>` and a `HashBuilder`. `final()` hashes the full buffer. `HashingOutputBackend<HasherT>` implements `OutputBackend`, storing output hashes in a `StringMap` guarded by `std::mutex`. `HashingOutputFile<HasherT>` finalizes hash on `keep()` and discards trivially on `discard()`.

Dependencies/integration: plugs into `VirtualOutputBackend` / `VirtualOutputConfig` infrastructure. Uses `toStringRef` and `toHex` for result storage and presentation, and `raw_pwrite_stream` so clients can write as though targeting a file.

Risks: despite “no disk” behavior, content is still buffered entirely in memory before hashing; this is not streaming hashing of writes. `outputFiles()` and `getHashValueForFile()` are documented as not thread-safe during concurrent writes. Hash string storage depends on `HasherT::final()` returning something compatible with `toStringRef`.

Study notes: good example of adapting LLVM’s output abstraction layer for testing. The backend records raw hash bytes internally, returning hex only on query.
