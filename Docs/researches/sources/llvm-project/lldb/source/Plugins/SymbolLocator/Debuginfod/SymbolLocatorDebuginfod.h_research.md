# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Debuginfod/SymbolLocatorDebuginfod.h

## Purpose
Declares the Debuginfod symbol locator plugin.

## Important APIs/data structures
`SymbolLocatorDebuginfod` derives from `SymbolLocator` and declares plugin lifecycle, debugger setting initialization, instance creation, executable lookup, and symbol-file lookup.

## Control flow
The header defines static callbacks that the plugin manager invokes. The implementation has no per-instance lookup state; settings are managed by global plugin properties.

## Dependencies
Includes LLDB `Debugger`, `SymbolLocator`, and private declarations. The implementation adds LLVM Debuginfod and HTTP dependencies.

## Integration points
Registered under plugin name `debuginfod` and exposed through `plugin.symbol-locator.debuginfod` settings.

## Risks
The callback set intentionally omits download and bundle lookup callbacks. Any plugin-manager API change must be reflected in the registration call and declarations.

## Test/build signals
Compilation validates the symbol-locator callback signatures. Runtime tests should instantiate settings and perform lookup with a mock or controlled Debuginfod cache/server.
