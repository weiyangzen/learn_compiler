# Research: sources/llvm-project/clang/lib/DirectoryWatcher/windows/DirectoryWatcher-windows.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DirectoryWatcher/windows/DirectoryWatcher-windows.cpp`
- Purpose: Windows `DirectoryWatcher` backend using `ReadDirectoryChangesW` with overlapped I/O.
- Important symbols/config: `DirectoryWatcherWindows`, internal `EventQueue`, `InitialScan`, `WatcherThreadProc`, `NotifierThreadProc`, local `error()` helper, `DirectoryWatcher::create`. Uses `FILE_FLAG_OVERLAPPED`, `FILE_LIST_DIRECTORY`, and watches subtree changes.
- Dependencies: Win32 filesystem/event APIs, UTF conversion helpers, LLVM path/error helpers, shared directory-scan helpers.
- Integration role: One thread blocks on directory change notifications, another serializes callback delivery; initial synchronization waits until the watcher is active before scanning.
- Risks: Watches subtrees even though other platforms do not guarantee them; buffer underrun (`BytesTransferred == 0`) forces invalidation because events may be lost; callback delivery happens after UTF-16 to UTF-8 conversion and queueing, so ordering is serialized but not lossless under kernel overflow.
- Study notes: Compare with Linux/macOS: Windows guarantees the watcher is armed before initial scan via `WatcherActive`/`Ready`.
