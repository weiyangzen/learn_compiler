# Research: sources/llvm-project/clang/lib/DirectoryWatcher/default/DirectoryWatcher-not-implemented.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DirectoryWatcher/default/DirectoryWatcher-not-implemented.cpp`
- Purpose: Fallback backend for unsupported platforms.
- Important symbols/config: `DirectoryWatcher::create` returns `llvm::StringError` saying the feature is not implemented.
- Dependencies: Public `DirectoryWatcher` API and LLVM `Expected`/`StringError`.
- Integration role: Ensures the API fails cleanly at runtime instead of being absent at link time.
- Risks: No compile-time gating for callers; support is discovered only when `create()` is called.
- Study notes: This is the behavior selected by the CMake fallback branch.
