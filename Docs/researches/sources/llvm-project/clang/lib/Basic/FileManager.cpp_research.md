# Research: sources/llvm-project/clang/lib/Basic/FileManager.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/FileManager.cpp`
- Purpose: implements filesystem probing, path normalization, directory/file caching, virtual file support, bypass entries, real-path canonicalization, and file-buffer loading. Key symbols: `normalizeCacheKey`, `getDirectoryRef`, `getFileRef`, `getVirtualFileRef`, `getSTDIN`, `fillRealPathName`, `getBufferForFile`, `getCanonicalName`.
- Dependencies/integration: sits between Clang subsystems and `llvm::vfs::FileSystem` / `FileSystemStatCache`; `SourceManager`, module map handling, sanitizer/profile lists, and header search all rely on its canonicalized `FileEntryRef`/`DirectoryEntryRef` identity model. Risks/study notes: redirected VFS names intentionally blur requested vs external paths, virtual/real file merging can reuse inode entries across names, Windows path normalization is special-cased, and correctness depends on cache-key normalization plus UID/canonical-name consistency.
