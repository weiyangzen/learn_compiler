# Research: sources/llvm-project/llvm/include/llvm/Support/FileCollector.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/FileCollector.h`
- Purpose: records accessed files/directories and later materializes a replayable VFS overlay plus copied file tree.
- Important symbols: `FileCollectorBase` (`Seen`, `Mutex`, `addFile`, `addDirectory`), `FileCollector::PathCanonicalizer`, `writeMapping`, `copyFiles`, `createCollectorVFS`, and mapping helper `addFileToMapping`.
- Dependencies/integration: uses `StringMap`, `StringSet`, `VirtualFileSystem`, and `vfs::YAMLVFSWriter`; this sits between real filesystem access and virtual replay via `RedirectingFileSystem`.
- Risks/study notes: collection is lazy and captures final filesystem state, not point-in-time snapshots; canonicalization intentionally resolves directory symlinks but may preserve filename symlink ambiguity; concurrency is guarded, but correctness still depends on stable paths and post-collection copy success.
