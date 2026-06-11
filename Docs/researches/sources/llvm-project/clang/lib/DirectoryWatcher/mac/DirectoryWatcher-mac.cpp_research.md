# Research: sources/llvm-project/clang/lib/DirectoryWatcher/mac/DirectoryWatcher-mac.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DirectoryWatcher/mac/DirectoryWatcher-mac.cpp`
- Purpose: macOS `DirectoryWatcher` backend built on FSEvents with a serial dispatch queue.
- Important symbols/config: `DirectoryWatcherMac`, `EventStreamContextData`, `eventStreamCallback`, `createFSEventStream`, `stopFSEventStream`, `DirectoryWatcher::create`. Uses `kFSEventStreamCreateFlagFileEvents | kFSEventStreamCreateFlagNoDefer`.
- Dependencies: CoreServices/FSEvents, Grand Central Dispatch, LLVM path/error helpers, shared directory-scan helpers.
- Integration role: Starts FSEvent watching on a serial queue, performs the initial scan on that same queue, and translates coalesced FSEvent notifications into `Modified`, `Removed`, `WatchedDirRemoved`, or invalidation events.
- Risks: The file explicitly documents duplicate/coalesced event behavior from FSEvents; non-file and unsupported event classes often degrade to invalidation; implementation is compiled only for `TARGET_OS_OSX`, otherwise it returns a not-implemented error.
- Study notes: The queue ordering is the key correctness trick: watch begins before initial scan, and event handling is delayed until the scan finishes on the same serial queue.
