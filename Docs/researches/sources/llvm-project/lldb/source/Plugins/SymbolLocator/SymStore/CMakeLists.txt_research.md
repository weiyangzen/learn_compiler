# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/SymStore/CMakeLists.txt

## Purpose
Builds the Microsoft SymStore symbol locator plugin and generates its settings metadata.

## Important APIs/data structures
Generates `SymbolLocatorSymStoreProperties.inc` and `SymbolLocatorSymStorePropertiesEnum.inc` from the local `.td` file, then builds `lldbPluginSymbolLocatorSymStore` from `SymbolLocatorSymStore.cpp`.

## Control flow
TableGen targets are declared before the plugin target. The plugin target depends on generated property targets to avoid missing includes during parallel builds.

## Dependencies
Links `lldbCore`, `lldbHost`, `lldbSymbol`, and `LLVMHTTP`. Depends on LLDB TableGen support.

## Integration points
The generated settings are consumed by the plugin's `PluginProperties`; the library registers a symbol-file locator callback for SymStore PDB discovery.

## Risks
Missing `LLVMHTTP` breaks HTTP-backed symbol server lookup. Generated dependency omissions would cause flaky builds.

## Test/build signals
Build should generate property include files and link the plugin. Tests should confirm property registration targets exist and the plugin links with HTTP support.
