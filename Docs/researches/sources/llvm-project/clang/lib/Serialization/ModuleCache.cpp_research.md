# Research: sources/llvm-project/clang/lib/Serialization/ModuleCache.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/Serialization/ModuleCache.cpp`
- Purpose: implements the filesystem-backed module cache abstraction, including directory identity, pruning, timestamp maintenance, and atomic-ish read/write helpers.
- Important symbols/configuration: `ModuleCache::getDirectoryPtr`, `maybePruneImpl`, `writeImpl`, `readImpl`, and `CrossProcessModuleCache`; pruning uses `modules.timestamp`, file suffixes `.pcm`, `.timestamp`, and `modules.idx`.
- Dependencies: `InMemoryModuleCache`, `ModuleFile::getTimestampFilename`, LLVM filesystem APIs, sandbox disable, `LockFileManager`, `scope_exit`, `MemoryBuffer`.
- Integration role: `createCrossProcessModuleCache()` provides the default cache used by `ModuleManager`; it combines in-memory caching with filesystem lock/timestamp behavior and shared-directory canonicalization via `UniqueID`.
- Risks: pruning uses access times and a benign timestamp race, so behavior depends on filesystem semantics; `writeImpl()` relies on rename for replacement and preserves size/mtime from the temp file status; sandbox is bypassed for internal compiler I/O.
- Study notes: `getDirectoryPtr()` interns directories by filesystem `UniqueID`, avoiding duplicated cache-directory identities when multiple paths alias the same location.
