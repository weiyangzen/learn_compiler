# Research: sources/llvm-project/clang/include/clang/Basic/FileSystemStatCache.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/FileSystemStatCache.h`
- Purpose: declares a pluggable stat-cache interface for `FileManager`.
- Important symbols: abstract `FileSystemStatCache` with static dispatcher `get(...)` and virtual `getStat(...)`; concrete `MemorizeStatCalls` stores `llvm::StringMap<llvm::vfs::Status>` and overrides `getStat`.
- Dependencies: LLVM VFS/status/filesystem types, bump allocator, `StringMap`, `StringRef`.
- Integration role: used to reduce repeated filesystem `stat` traffic, especially for precompiled/pretokenized header workflows mentioned in comments.
- Risks: caching stale `Status` data can invalidate file-change detection assumptions if lifetime/invalidations are mishandled. The optional `vfs::File` output is intentionally awkward; implementers must respect ownership and file-vs-directory filtering.
- Study notes: this abstraction sits below `FileManager` lookup caches; it optimizes raw stat calls rather than high-level `FileEntry` objects.
