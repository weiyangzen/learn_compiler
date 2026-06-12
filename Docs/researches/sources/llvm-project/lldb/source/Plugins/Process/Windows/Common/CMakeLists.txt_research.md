# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/CMakeLists.txt

## Purpose
This CMake file declares the `lldbPluginProcessWindowsCommon` LLDB plugin library. It collects the common Windows process plugin implementation, native process/thread support, register contexts for multiple Windows architectures, and debugger support code.

## Important APIs/data structures
The main API is the `add_lldb_library(... PLUGIN ...)` build declaration. Its source list includes process control (`ProcessWindows.cpp`, `NativeProcessWindows.cpp`, `ProcessDebugger.cpp`), thread support (`DebuggerThread.cpp`, `NativeThreadWindows.cpp`, `TargetThreadWindows.cpp`), delegates/logging, MSVCRT frame recognition, native register contexts for ARM/ARM64/i386/WoW64/x86_64, and architecture-specific `RegisterContextWindows_*` files.

## Control flow
There is no program runtime flow. CMake evaluates this file during configuration, creates a plugin target, compiles the listed sources, links LLVM `Support`, links LLDB libraries, and links Windows system libraries.

## Dependencies
The target links `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbPluginDynamicLoaderWindowsDYLD`, `lldbSymbol`, `lldbTarget`, plus Windows libraries `ws2_32`, `rpcrt4`, and `psapi`. It requires the source files in this directory and subdirectories to compile as part of the LLDB build.

## Integration points
This target integrates the Windows process plugin into LLDB's plugin system. Other LLDB components depend on the plugin registration and linked target to debug Windows processes, inspect registers, handle native process events, and use Windows dynamic-loader behavior.

## Risks
Missing a new architecture-specific source here can compile locally only when not building that path, then fail or omit functionality on Windows. The unconditional Windows system libraries imply this target should be built only in compatible toolchain contexts. Link dependency drift can appear as unresolved symbols when source files add new LLDB subsystem calls.

## Test/build signals
Primary signals are CMake configuration, target compilation, and plugin linkage. Functional signals include LLDB Windows process launch/attach tests, native register context tests for each architecture, dynamic loader tests, and MSVCRT frame recognizer coverage.
