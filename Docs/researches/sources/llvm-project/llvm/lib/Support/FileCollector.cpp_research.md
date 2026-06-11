# Research: sources/llvm-project/llvm/lib/Support/FileCollector.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/FileCollector.cpp`
- Purpose/integration: records files/directories touched through a VFS and can materialize a copied tree plus YAML VFS overlay, used by tooling that wants reproducible file sets.
- Key symbols/deps/risks/study notes: `FileCollectorBase` synchronizes `addFile/addDirectory`; `FileCollector::PathCanonicalizer` normalizes absolute/native paths, resolves directory symlinks via cached `getRealPath`, and maps canonical virtual paths to real copy destinations; `copyFiles()` recreates directories, copies files, permissions, and timestamps; `writeMapping()` configures `VFSWriter` case sensitivity and emits overlay YAML. Integration hinges on `createCollectorVFS()`, which wraps a base `vfs::FileSystem` and intercepts `status/openFileForRead/dir_begin/getRealPath`; risks are partial-error handling when `StopOnError=false`, real-path assumptions for nonexistent paths, and correctness on case-insensitive filesystems.
