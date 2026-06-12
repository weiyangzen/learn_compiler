# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/CMakeLists.txt

## Purpose

This CMake file defines the `lldbPluginAppleObjCRuntime` plugin library. It gathers the Apple Objective-C runtime sources into one LLDB plugin target and declares the LLVM, LLDB, and Clang libraries needed to build it.

## Important APIs/data structures

- `add_lldb_library(lldbPluginAppleObjCRuntime PLUGIN ...)` creates a plugin target.
- Sources include Apple runtime versions, trampoline handling, declaration vending, class descriptors, type encoding parsing, and thread plans.
- `LINK_COMPONENTS Support` pulls in LLVM Support.
- `LINK_LIBS` lists LLDB component libraries used by the plugin.
- `CLANG_LIBS clangAST` links Clang AST support.

## Control flow

CMake evaluates this file when the parent ObjC runtime directory calls `add_subdirectory(AppleObjCRuntime)`. The target is then compiled from the listed `.cpp` files and linked with the declared component dependencies.

## Dependencies

The target depends on LLDB breakpoint, core, expression, host, interpreter, symbol, target, utility, value-object, Clang expression parser, C++ runtime plugin, and Clang type-system plugin libraries. This matches the implementation's use of commands, target/process access, expression utility functions, Clang type construction, and dynamic values.

## Integration points

The produced plugin is included under the Objective-C language runtime build. It supplies the Apple-specific runtime implementation used by LLDB plugin registration and Objective-C debugging on Apple runtimes.

## Risks

Missing a source file would cause unresolved symbols or silently omit runtime functionality. Missing link libraries can show up as platform-specific linker errors because many implementation dependencies are only reached through runtime-specific paths. Adding new code that uses additional Clang or LLDB components may require updating this file.

## Test/build signals

The primary signal is successful configuration, compilation, and linking of `lldbPluginAppleObjCRuntime`. Runtime smoke tests include plugin registration and Objective-C stepping/dynamic type behavior, but this file itself is validated mainly by build graph correctness.
