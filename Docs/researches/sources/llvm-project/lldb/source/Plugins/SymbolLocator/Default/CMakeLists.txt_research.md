# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Default/CMakeLists.txt

## Purpose
Builds the default local filesystem symbol locator plugin.

## Important APIs/data structures
Declares `lldbPluginSymbolLocatorDefault` from `SymbolLocatorDefault.cpp` and links `lldbCore`, `lldbHost`, and `lldbSymbol`.

## Control flow
The parent `SymbolLocator` CMake file adds this subdirectory after Debuginfod and SymStore. The target then contributes the local fallback plugin to the build.

## Dependencies
Depends on LLDB CMake plugin helpers and core/host/symbol libraries. No generated settings are involved.

## Integration points
The built plugin registers callbacks for local executable and symbol-file lookup.

## Risks
Because this plugin is a fallback, moving it earlier in parent ordering can prevent remote locators from running. Link dependencies need updates if implementation gains new platform libraries.

## Test/build signals
Build should produce the plugin on all supported systems. Runtime tests should verify local search paths work after higher-priority locators miss.
