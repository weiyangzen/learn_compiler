# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/CMakeLists.txt

## Purpose

This CMake file defines the common Objective-C language runtime library target and includes the Apple and GNUstep Objective-C runtime plugin subdirectories.

## Important APIs/data structures

- `add_lldb_library(lldbPluginObjCRuntime ObjCLanguageRuntime.cpp ...)` builds the shared Objective-C runtime base implementation.
- `LINK_LIBS` declares dependencies on LLDB core, symbol, target, and utility libraries.
- `add_subdirectory(AppleObjCRuntime)` includes Apple runtime plugins.
- `add_subdirectory(GNUstepObjCRuntime)` includes GNUstep/libobjc2 runtime plugins.

## Control flow

During CMake configuration, the common target is declared first, then the Apple and GNUstep runtime subdirectories are evaluated. This ensures the base Objective-C runtime library is available to platform-specific runtime targets.

## Dependencies

The common runtime target depends only on LLDB libraries needed by `ObjCLanguageRuntime.cpp`. Subdirectory targets add their own larger dependency sets for expressions, Clang, breakpoints, and interpreter support.

## Integration points

This file is the build aggregation point for all Objective-C language runtime support under LLDB. Consumers of Objective-C runtime functionality link against the common runtime and load the platform-specific plugin selected at runtime.

## Risks

If a runtime subdirectory is omitted, that platform's Objective-C plugin will not build or register. If common runtime dependencies grow and this file is not updated, link failures may occur in shared or static builds.

## Test/build signals

Successful CMake configuration should create `lldbPluginObjCRuntime`, `lldbPluginAppleObjCRuntime`, and `lldbPluginGNUstepObjCRuntime` targets. Build failures here indicate dependency or source-list drift in the Objective-C runtime layer.
