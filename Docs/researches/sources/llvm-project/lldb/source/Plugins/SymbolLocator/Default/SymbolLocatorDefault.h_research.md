# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Default/SymbolLocatorDefault.h

## Purpose
Declares the default symbol locator plugin for local executable and debug-file discovery.

## Important APIs/data structures
The class derives from `SymbolLocator` and declares plugin lifecycle, `CreateInstance`, `LocateExecutableObjectFile`, `LocateExecutableSymbolFile`, and `DownloadObjectAndSymbolFile`.

## Control flow
All lookup operations are static callbacks registered during initialization. The class itself stores no state.

## Dependencies
Includes LLDB `SymbolLocator` and private declarations; implementation supplies filesystem and object-file dependencies.

## Integration points
Plugin name is `Default`. It is called by the plugin manager when symbol vendors need local fallback lookup.

## Risks
As the default fallback, overly broad matches can suppress later lookup attempts. Callback signature drift would break registration.

## Test/build signals
Compilation validates plugin interface conformance. Tests should validate no-download behavior and local lookup callback results.
