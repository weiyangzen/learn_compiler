# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/CMakeLists.txt

## Purpose
Defines the CMake build target for LLDB's macOS Objective-C++ host implementation library.

## Important APIs/Data Structures
- `remove_module_flags()` adjusts compilation mode for Objective-C++ sources.
- `add_lldb_library(lldbHostMacOSXObjCXX NO_PLUGIN_DEPENDENCIES ...)` builds `Host.mm`, `HostInfoMacOSX.mm`, `HostThreadMacOSX.mm`, and `MemoryMonitorMacOSX.mm`.
- Links LLVM Support/TargetParser, `lldbUtility`, `${EXTRA_LIBS}`, and the Security framework.

## Control Flow
CMake locates the Security framework, defines include directories, declares sources and dependencies, then applies target-specific compile options disabling Objective-C exceptions and suppressing deprecated-declaration warnings.

## Dependencies
Depends on LLDB's CMake helper macros, the parent include directory, LLDB utility library, LLVM components, extra platform libraries, and Apple Security.framework.

## Integration Points
This target provides the macOS-specific Host and HostInfo symbols consumed by the broader LLDB host library on Apple builds.

## Risks
Missing Security.framework or incorrect Objective-C++ flags will break macOS host builds. Suppressing deprecated declarations can hide API migration needs.

## Test/Build Signals
The primary signal is a successful macOS CMake build linking `lldbHostMacOSXObjCXX`. Build logs should show the four Objective-C++ sources compiled with `-fno-objc-exceptions`.
