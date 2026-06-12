# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/CMakeLists.txt

## Purpose
Configures the `SymbolLocator` plugin family and orders locator subdirectories.

## Important APIs/data structures
Sets directory property `LLDB_PLUGIN_KIND` to `SymbolLocator`. Adds subdirectories `Debuginfod`, `SymStore`, `Default`, and Darwin-only `DebugSymbols`.

## Control flow
CMake processes locator plugins in the listed order. The comment documents that order matters because the first locator result can prevent later searches; `Debuginfod` must run before `Default` so split/stripped DWARF can be requested remotely before a stripped local binary satisfies the lookup.

## Dependencies
Depends on CMake system name detection for Darwin gating. Each subdirectory owns its library dependencies.

## Integration points
Defines the plugin set consumed by `PluginManager::LocateExecutableObjectFile`, `LocateExecutableSymbolFile`, and related symbol lookup APIs.

## Risks
Changing order can alter runtime symbol lookup semantics. Enabling `DebugSymbols` outside Darwin would fail because that implementation depends on macOS frameworks.

## Test/build signals
Build configuration should show Debuginfod, SymStore, and Default on all supported systems, plus DebugSymbols only on Darwin. Tests for locator ordering should verify remote/unstripped lookup is not shadowed by Default.
