# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CMakeLists.txt

## Purpose
This CMake file defines the LLDB C++ language plugin target. It generates C++ language plugin property headers, builds the core C++ language implementation plus many STL formatter sources, links LLDB and LLVM dependencies, and declares generated-header dependencies.

## Important APIs and Data Structures
The file uses `lldb_tablegen` to generate `LanguageCPlusPlusProperties.inc`, `LanguageCPlusPlusPropertiesEnum.inc`, and `LanguageCPlusPlusProperties.json` from `LanguageCPlusPlusProperties.td`. It defines `add_lldb_library(lldbPluginCPlusPlusLanguage PLUGIN ...)` with sources including `BlockPointer.cpp`, `Coroutines.cpp`, `CPlusPlusLanguage.cpp`, `CPlusPlusNameParser.cpp`, generic formatter files, libc++ formatter files, libstdc++ formatter files, MSVC STL formatter files, and `MSVCUndecoratedNameParser.cpp`.

## Control flow
CMake schedules property generation first, defines the plugin target with all C++ language and formatter sources, links LLVM Support and LLDB libraries, and then adds explicit target dependencies on generated property include files.

## Dependencies
The plugin links against `lldbCore`, `lldbDataFormatters`, `lldbHost`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, `lldbValueObject`, `lldbPluginCPPRuntime`, and `lldbPluginTypeSystemClang`. These cover plugin registration, data visualization, type/symbol access, target/value-object handling, C++ runtime integration, and Clang type construction.

## Integration points
The target is the build container for the C++ language plugin and all built-in C++ data formatters. Generated property headers are included by `CPlusPlusLanguage.cpp` for display settings. The source list connects language-level behavior with formatter implementations for libc++, libstdc++, MSVC STL, coroutine handles, block pointers, and string/generic types.

## Risks
The source list is broad and must stay synchronized with formatter implementation files. Missing generated dependencies could cause parallel build races. Adding formatter code often requires both source-list changes here and registration changes in `CPlusPlusLanguage.cpp`.

## Test/Build Signals
Build signals include successful TableGen generation and linking of `lldbPluginCPlusPlusLanguage`. Runtime tests should validate plugin registration, C++ frame formatting, method-name parsing, source-file detection, and formatter coverage across libc++, libstdc++, and MSVC STL layouts.
