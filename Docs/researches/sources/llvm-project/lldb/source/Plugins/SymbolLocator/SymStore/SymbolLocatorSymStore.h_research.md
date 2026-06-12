# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/SymStore/SymbolLocatorSymStore.h

## Purpose
Declares the SymStore symbol locator plugin and a small public parsing/cache utility surface used by the implementation and tests.

## Important APIs/data structures
`SymbolLocatorSymStore` inherits `SymbolLocator`, defines plugin name `symstore`, and declares lifecycle, debugger initialization, creation, and symbol-file lookup callbacks. `LookupEntry` stores a SymStore source and optional cache. Static helpers parse environment symbol paths and compute the default cache path.

## Control flow
The plugin manager calls `LocateExecutableSymbolFile` during symbol resolution. Tests or implementation helpers can call `ParseEnvSymbolPaths` to turn semicolon-separated symbol paths into ordered lookup entries.

## Dependencies
Includes `Debugger`, `SymbolLocator`, and LLDB private declarations. Implementation adds options, filesystem, HTTP, and LLVM support dependencies.

## Integration points
Participates in the symbol locator plugin registry and exposes settings under `plugin.symbol-locator.symstore` during debugger initialization.

## Risks
The header comment says the plugin can work cross-platform but focuses on PDB/PE-COFF. Callers should not assume executable lookup support because only symbol-file lookup is registered.

## Test/build signals
Header compilation validates callback signatures and the test-visible `LookupEntry` shape. Unit tests should target `ParseEnvSymbolPaths` and `GetSystemDefaultCachePath`.
