# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/GNUstepObjCRuntime/CMakeLists.txt

## Purpose

This CMake file defines the `lldbPluginGNUstepObjCRuntime` plugin library for GNUstep/libobjc2 Objective-C runtime support.

## Important APIs/data structures

- `add_lldb_library(lldbPluginGNUstepObjCRuntime PLUGIN GNUstepObjCRuntime.cpp ...)` creates the plugin target.
- `LINK_COMPONENTS Support` links LLVM Support.
- `LINK_LIBS` includes LLDB breakpoint, core, expression, host, interpreter, symbol, target, utility, value-object, Clang expression parser, and Clang type-system plugin libraries.
- `CLANG_LIBS clangAST` links Clang AST support.

## Control flow

The parent Objective-C CMake file includes this directory with `add_subdirectory(GNUstepObjCRuntime)`. CMake then builds the single GNUstep runtime implementation source into a loadable LLDB plugin.

## Dependencies

The target's dependency set supports plugin registration, module inspection, dynamic values, expression utility functions, Clang type interactions, and exception breakpoints used by `GNUstepObjCRuntime.cpp`.

## Integration points

The built plugin registers as `gnustep-objc-libobjc2` and is selected for non-Apple Objective-C processes where GNUstep/libobjc2 runtime markers are found.

## Risks

The dependency list is broader than the current minimal implementation in some areas, but removing libraries prematurely can break future or platform-specific code paths. New implementation features may require additional sources or link libraries.

## Test/build signals

Successful compilation and linking of `lldbPluginGNUstepObjCRuntime` is the direct signal. Runtime smoke tests should verify plugin creation for ELF `libobjc.so` or Windows `objc.dll` targets with required runtime symbols.
