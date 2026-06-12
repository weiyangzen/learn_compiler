# Research: sources/llvm-project/lldb/source/Plugins/Platform/CMakeLists.txt

## Purpose
This parent CMake file defines the LLDB plugin kind for platform plugins and includes all platform plugin subdirectories.

## Important APIs/data structures
It sets the directory property `LLDB_PLUGIN_KIND` to `Platform` and configures `LLDB_TOLERATED_PLUGIN_DEPENDENCIES` to allow dependencies on `DynamicLoader`, `ObjectContainer`, and `Process`. It then calls `add_subdirectory` for AIX, Android, FreeBSD, gdb-server, Linux, MacOSX, NetBSD, OpenBSD, POSIX, QemuUser, WebAssembly, and Windows.

## Control flow
CMake applies the directory properties to child plugin builds, then descends into each platform subdirectory. Each child directory contributes its own plugin target and source list. The order places POSIX after several POSIX-derived platforms, but target dependency resolution is handled by named linked libraries rather than directory order alone.

## Dependencies
The file depends on child CMake files existing for every listed subdirectory. The tolerated dependency property documents cross-plugin dependency categories that platform plugins are allowed to reference.

## Integration points
This is the central inclusion point for the platform plugin family. The listed source files for AIX, Android, FreeBSD, Linux, and MacOSX are reached through this parent file and their respective subdirectory files.

## Risks
Removing or renaming a subdirectory here can silently exclude an entire platform plugin from the build. Adding a platform plugin without updating this file prevents it from participating. Incorrect tolerated dependency settings can either block legitimate platform dependencies or allow dependencies that complicate plugin loading.

## Test/build signals
CMake configuration should show every listed platform subdirectory being processed. Build signals are the presence of platform plugin targets from each child. A packaging or plugin enumeration test should verify expected platform plugins are available after a full LLDB build.
