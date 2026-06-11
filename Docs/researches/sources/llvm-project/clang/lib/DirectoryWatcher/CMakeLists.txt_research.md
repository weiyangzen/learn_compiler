# Research: sources/llvm-project/clang/lib/DirectoryWatcher/CMakeLists.txt

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/DirectoryWatcher/CMakeLists.txt`
- Purpose: Platform-selective build configuration for `clangDirectoryWatcher`.
- Important symbols/config: Chooses `DirectoryScanner.cpp` plus one backend source based on platform/header availability. Apple uses CoreServices when present; Linux uses `sys/inotify.h` and `Threads`; Windows uses the Win32 backend; other platforms fall back to `default/DirectoryWatcher-not-implemented.cpp`.
- Dependencies: `CheckIncludeFiles`, `find_package(Threads)`, `LLVM_LINK_COMPONENTS support`, `add_clang_library`.
- Integration role: Controls which watcher implementation is compiled and linked into the library, including OS-specific frameworks/system libs.
- Risks: On Linux/macOS, feature detection is header-based, so missing headers silently change behavior to a less capable backend or no backend; thread library linking is always public via `CMAKE_THREAD_LIBS_INIT`.
- Study notes: Useful for understanding why `DirectoryWatcher::create` availability differs by build host and configuration.
