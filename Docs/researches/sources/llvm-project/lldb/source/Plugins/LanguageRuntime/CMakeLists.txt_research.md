# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CMakeLists.txt

## Purpose
Configures the top-level LLDB language-runtime plugin directory.

## Important APIs and Data Structures
The file sets `LLDB_PLUGIN_KIND` to `LanguageRuntime` and allows `TypeSystem` as a tolerated plugin dependency. It adds the `CPlusPlus` and `ObjC` runtime subdirectories.

## Control flow
CMake processes this directory before descending into concrete runtime implementations. The directory properties affect child plugin targets, then `add_subdirectory` includes C++ and Objective-C runtime build definitions.

## Dependencies
This file depends on LLDB's CMake plugin macros and the existence of `CPlusPlus` and `ObjC` subdirectories.

## Integration points
The file is the build-system entry point that makes language runtimes available to the LLDB plugin build. Runtime plugins built below it are registered at runtime by their C++ code.

## Risks
Changing the directory property can affect all child runtime plugins. Removing a subdirectory would silently remove a whole language runtime family from the build.

## Test/Build Signals
CMake configure should include both C++ and Objective-C runtime targets. A full LLDB plugin build is the primary signal.
