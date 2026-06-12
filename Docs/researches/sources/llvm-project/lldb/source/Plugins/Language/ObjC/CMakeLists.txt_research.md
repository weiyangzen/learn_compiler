# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CMakeLists.txt

## Purpose
This CMake file defines the LLDB Objective-C language plugin target, `lldbPluginObjCLanguage`. It collects ObjC formatter/runtime source files and declares the LLDB, Clang, and plugin libraries required to build them.

## Important APIs/data structures
The key build API is `add_lldb_library(... PLUGIN ...)`. The source list includes `ObjCLanguage.cpp`, CF helpers, Cocoa summaries, CoreMedia, collection formatters, error/exception/index path/string formatters, and set/dictionary/array support. `LINK_LIBS` names LLDB component libraries and required plugins, while `CLANG_LIBS` adds `clangAST`.

## Control flow
CMake configures one plugin library from the listed sources. It conditionally adds `-Wno-gnu-anonymous-struct` when `CXX_SUPPORTS_NO_GNU_ANONYMOUS_STRUCT` is true and `-Wno-nested-anon-types` when `CXX_SUPPORTS_NO_NESTED_ANON_TYPES` is true.

## Dependencies
The target links against LLDB core, data formatter, expression, host, symbol, target, utility, value object, Apple ObjC runtime, and Clang type system components. It depends on compiler feature checks for warning suppressions used by Foundation layout structs and anonymous/nested types.

## Integration points
This file is the build integration point for every ObjC formatter source in this subset. Adding or removing formatter implementations requires updating this source list and possibly the linked component libraries.

## Risks
Missing a source file produces unresolved formatter symbols or unavailable registrations. Missing linked libraries produce link failures. Warning suppression conditions matter because several formatter implementation files model Foundation layouts with constructs that can trigger compiler-specific warnings.

## Test/build signals
The primary signal is successful CMake generation and compilation of `lldbPluginObjCLanguage`. Link errors identify missing dependencies; formatter runtime tests validate that included source files are registered and executable in LLDB.
