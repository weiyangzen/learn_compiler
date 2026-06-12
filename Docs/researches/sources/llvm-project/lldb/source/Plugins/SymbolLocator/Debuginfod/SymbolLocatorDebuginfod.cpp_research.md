# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Debuginfod/SymbolLocatorDebuginfod.cpp

## Purpose
Implements LLDB's Debuginfod locator for downloading executable and debug-info artifacts by build ID.

## Important APIs/data structures
Important functions are `Initialize`, `DebuggerInitialize`, `LocateExecutableObjectFile`, `LocateExecutableSymbolFile`, and the helper `GetFileForModule`. `PluginProperties` manages `server-urls`, `cache-path`, and `timeout` settings. It uses LLVM Debuginfod APIs including `getDefaultDebuginfodUrls`, `setDefaultDebuginfodUrls`, `getCachedOrDownloadArtifact`, and URL builders for executable/debuginfo paths.

## Control flow
Initialization registers locator callbacks once and initializes `llvm::HTTPClient`. Debugger initialization installs global settings. Lookup validates UUID, Debuginfod availability, and external lookup settings, resolves cache and timeout, builds a URL path from the module build ID, derives a cache filename, and returns a `FileSpec` when download/cache lookup succeeds.

## Dependencies
Depends on LLDB plugin/settings APIs, `ModuleList` global properties, LLVM Debuginfod, LLVM HTTP, and LLDB logging.

## Integration points
Runs before Default in the parent CMake ordering, allowing remote unstripped/debug artifacts to be found before local fallback. Used by symbol vendors through `PluginManager::LocateExecutableObjectFile` and `LocateExecutableSymbolFile`.

## Risks
No valid UUID, disabled external lookup, invalid cache path, unavailable HTTP/Debuginfod, or timeout failures all return no result. Setting changes must update LLVM's default Debuginfod URL storage while preserving string lifetimes through `Args`.

## Test/build signals
Tests should cover environment-derived URLs, setting overrides, empty/invalid cache path, disabled external lookup, executable vs debuginfo URL generation, cache filename handling, and graceful download failures.
