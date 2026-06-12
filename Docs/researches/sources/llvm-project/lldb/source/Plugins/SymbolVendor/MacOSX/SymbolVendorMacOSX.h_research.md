# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/MacOSX/SymbolVendorMacOSX.h

## Purpose
Declares the MacOSX symbol vendor plugin class for Mach-O/dSYM symbol handling.

## Important APIs/data structures
`SymbolVendorMacOSX` inherits `SymbolVendor`, exposes plugin name `macosx`, and declares lifecycle, description, factory, and constructor methods.

## Control flow
The plugin manager invokes `CreateInstance` for modules; the implementation validates Mach-O object files and chooses dSYM or original-object representations.

## Dependencies
Includes LLDB `SymbolVendor` and private declarations. Implementation depends on Mach-O object files, symbol locators, and plist parsing.

## Integration points
Registered as a symbol vendor for Darwin-style Mach-O modules and dSYM debug info.

## Risks
All behavior is factory-driven, so incorrect factory selection would attach this vendor to non-Mach-O modules. The class itself carries no additional state beyond base `SymbolVendor`.

## Test/build signals
Compilation validates factory signatures. Runtime tests should verify plugin name and Mach-O-only selection.
