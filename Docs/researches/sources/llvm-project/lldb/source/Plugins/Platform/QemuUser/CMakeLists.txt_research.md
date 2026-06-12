# Research: sources/llvm-project/lldb/source/Plugins/Platform/QemuUser/CMakeLists.txt

## Purpose
Builds the QEMU user-mode LLDB platform plugin and generates its setting metadata.

## Important APIs/data structures
Runs `lldb_tablegen` for property definitions, enum definitions, and JSON from `PlatformQemuUserProperties.td`, then declares `lldbPluginPlatformQemuUser` from `PlatformQemuUser.cpp`.

## Control flow
TableGen targets are created first. The plugin library links LLVM Support and `lldbUtility`, then declares dependencies on generated property `.inc` targets.

## Dependencies
Depends on LLDB TableGen infrastructure, LLVM Support, and LLDB utility library.

## Integration points
Generated includes are consumed by `PlatformQemuUser.cpp` for plugin settings.

## Risks
The JSON generation target is not listed in `add_dependencies`, so consumers relying on the JSON artifact must be covered elsewhere in the build.

## Test/build signals
Build validation should verify property `.inc` generation and successful compilation/linking of `lldbPluginPlatformQemuUser`.
