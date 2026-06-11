# Research: sources/llvm-project/clang/lib/DependencyScanning/InProcessModuleCache.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DependencyScanning/InProcessModuleCache.cpp`
- Purpose: Provides an in-process `ModuleCache` implementation backed by shared `ModuleCacheEntries`, with memory copies of PCM contents and advisory locking semantics.
- Important symbols/config: `ModuleCacheEntries::flush`, `ReaderWriterLock`, `InProcessModuleCache::{getLock,getModuleTimestamp,updateModuleTimestamp,write,read}`, `makeInProcessModuleCache`. Entry states distinguish unknown/read/written buffers.
- Dependencies: Clang `ModuleCache`/`InMemoryModuleCache`, LLVM advisory locks, filesystem helpers, memory buffers, sandbox bypass APIs.
- Integration role: Used by dependency scanning and async module compilation so module cache coordination stays inside the process and can be shared across worker activity without relying purely on filesystem locks.
- Risks: `flush()` is best-effort and ignores write failures; `ReaderWriterLock` emulates advisory locking with generation counters and condition variables, so misuse could produce subtle wake/unlock races; `read()` caches on-disk content once and then prefers any later in-memory write.
- Study notes: The distinction between `Timestamp` and `ModTime` matters: one is used for build-session freshness, the other tracks PCM payload metadata.
