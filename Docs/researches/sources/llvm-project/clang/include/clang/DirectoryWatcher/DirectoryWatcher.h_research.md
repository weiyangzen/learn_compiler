# Research: sources/llvm-project/clang/include/clang/DirectoryWatcher/DirectoryWatcher.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/DirectoryWatcher/DirectoryWatcher.h`
- Purpose: abstract API for OS-backed watching of a flat directory and delivering batched file change events.
- Important symbols: `DirectoryWatcher::Event` with `Removed`, `Modified`, `WatchedDirRemoved`, and `WatcherGotInvalidated`; static `create(Path, Receiver, WaitForInitialSync)` constructs an implementation.
- Dependencies/integration: uses LLVM `Expected`/`Error` and callback-based delivery; no LLVM VFS support.
- Risks: comments document many limitations: flat directories only, unspecified behavior for subdirectories, mmap/NFS/virtual FS updates, deletion races during initial scan, and invalidation when OS resources are exhausted.
- Study notes: consumers must treat `WatcherGotInvalidated` as terminal and rebuild the watcher.
