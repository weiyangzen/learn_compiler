# Research: sources/llvm-project/lldb/source/Plugins/Language/CMakeLists.txt

## Purpose
Defines the parent CMake configuration for LLDB language plugins.

## Important APIs and Data Structures
- Sets `LLDB_PLUGIN_KIND` to `Language`.
- Sets tolerated plugin dependencies to `LanguageRuntime` and `TypeSystem`.
- Adds subdirectories for `CPlusPlus`, `ObjC`, and `ObjCPlusPlus`.

## Control flow
During CMake configuration, this file labels the directory as language plugin territory, allows specific cross-plugin dependencies, and delegates each concrete language plugin to a subdirectory.

## Dependencies
Depends on LLDB's plugin CMake infrastructure and the three language plugin subdirectories.

## Integration points
This is the build entry point that brings C++, Objective-C, and Objective-C++ language support plugins into the LLDB build.

## Risks
New language plugin directories require updates here. The tolerated dependency list affects plugin layering validation and should stay limited to actual language-plugin needs.

## Test/Build Signals
CMake generation should include all three subdirectories. Plugin builds and language-specific formatter tests validate the configured hierarchy.
