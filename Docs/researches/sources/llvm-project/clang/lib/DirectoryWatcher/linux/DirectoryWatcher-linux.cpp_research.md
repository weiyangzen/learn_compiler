# Research: sources/llvm-project/clang/lib/DirectoryWatcher/linux/DirectoryWatcher-linux.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DirectoryWatcher/linux/DirectoryWatcher-linux.cpp`
- Purpose: Linux `DirectoryWatcher` backend using `inotify` for change events and `epoll` + pipe signaling for coordinated shutdown.
- Important symbols/config: `SemaphorePipe`, `EventQueue`, `DirectoryWatcherLinux`, `InotifyPollingLoop`, `InitialScan`, `EventReceivingLoop`, `DirectoryWatcher::create`. Watches `IN_CREATE`, `IN_DELETE`, `IN_MODIFY`, move events, self-delete/self-move, and optionally `IN_EXCL_UNLINK`.
- Dependencies: POSIX threading and fd APIs, `epoll`, `inotify`, LLVM retry/scope-exit helpers, shared directory-scan helpers.
- Integration role: Provides low-latency file event delivery plus an initial snapshot. One thread polls kernel events into a queue; another serializes delivery to the user callback.
- Risks: Unknown or malformed inotify payloads intentionally hit `llvm_unreachable`; callbacks are serialized through a second thread, but shutdown is reentrant and signaled in multiple places; subdirectories are not treated specially beyond raw inotify events on the watched directory.
- Study notes: The design goal is callback thread-safety, not minimal threading. `WaitForInitialSync` only affects when the initial directory scan runs relative to event delivery.
