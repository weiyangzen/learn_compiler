# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/CMakeLists.txt

## Purpose
Defines the `lldbPluginProcessLinux` library target and lists the Linux process-plugin source files and link dependencies.

## Important APIs/data structures
The key build API is `add_lldb_library`. The source list includes Intel PT tracing files, native process/thread files, architecture-specific register contexts, perf/procfs helpers, and software single-step checks.

## Control flow
CMake configures one library target from the listed sources, then attaches LLVM components and LLDB libraries. Build-time platform guards inside individual source files decide which architecture-specific implementations contribute code on a given host.

## Dependencies
The target links LLVM `Support` and `TargetParser`, plus LLDB `Core`, `Host`, `Symbol`, `Target`, `Utility`, `ProcessPOSIX`, and `ProcessUtility` libraries. Those dependencies provide process abstractions, register metadata, host support, tracing packet types, and shared POSIX process logic.

## Integration points
This file is the build integration point for every Linux source in this work item. Adding or removing a Linux process-plugin implementation requires updating this source list so the file participates in the plugin library.

## Risks
Missing a source from this list can compile headers successfully while leaving methods undefined at link time. Extra architecture files are listed together, so correctness depends on preprocessor guards in those files and on platform headers being available as expected.

## Test/build signals
The main signal is successful configuration and link of `lldbPluginProcessLinux`. Link failures for Intel PT, native process, or register context symbols point back to this target composition.
