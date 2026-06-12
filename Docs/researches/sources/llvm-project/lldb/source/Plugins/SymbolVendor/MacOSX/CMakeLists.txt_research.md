# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/MacOSX/CMakeLists.txt

## Purpose
Builds the Darwin/Mach-O symbol vendor plugin.

## Important APIs/data structures
Uses `add_lldb_library(lldbPluginSymbolVendorMacOSX PLUGIN ...)` with `SymbolVendorMacOSX.cpp`. Links `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbPluginObjectFileMachO`.

## Control flow
Included only on Darwin by the parent CMake file, then compiled as a plugin library.

## Dependencies
Requires the Mach-O object-file plugin and host/core/symbol libraries. The implementation also uses XML/plist parsing and dSYM lookup facilities.

## Integration points
Produces plugin `macosx`, which connects Mach-O modules to matching dSYM files or the original object file.

## Risks
Building outside Darwin would be inappropriate because the parent controls platform inclusion and the behavior is dSYM/Mach-O specific.

## Test/build signals
Darwin builds should produce the plugin. Tests should cover matching dSYM UUIDs, source remapping plist parsing, and fallback to the original object file.
