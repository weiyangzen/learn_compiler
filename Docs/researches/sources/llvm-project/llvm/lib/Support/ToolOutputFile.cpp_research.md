# Research: sources/llvm-project/llvm/lib/Support/ToolOutputFile.cpp

Source group: `group-006390-b11e4a9d7acc`
Grouped report: `Docs/researches/groups/group-006390-b11e4a9d7acc_research.md`

## `sources/llvm-project/llvm/lib/Support/ToolOutputFile.cpp`
- Purpose: wraps output stream creation with automatic cleanup semantics so partially written tool outputs are deleted on failure or signal termination.
- Important symbols: `CleanupInstaller` registers `sys::RemoveFileOnSignal()` unless the target is `"-"`; its destructor removes the file unless `Keep` was set, then unregisters signal cleanup. `ToolOutputFile` owns either `outs()` for stdout or a `raw_fd_ostream` in `OSHolder`.
- Dependencies: LLVM filesystem and signal cleanup helpers; stdout is special-cased by `isStdout(Filename)`.
- Integration role: lets frontends and tools write outputs safely without manually coordinating “keep on success” vs “delete on failure” behavior.
- Risks: cleanup correctness depends on the caller marking success via the class API in the header; this `.cpp` only shows constructor/destructor behavior. The `FD` constructor assumes ownership behavior via `raw_fd_ostream(FD, true)` and still installs filename-based cleanup.
- Study notes: open failure disables later deletion by setting `Installer.Keep = true`, avoiding bogus removal attempts for files that were never created.
