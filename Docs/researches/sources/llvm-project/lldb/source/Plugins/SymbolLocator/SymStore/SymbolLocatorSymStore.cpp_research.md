# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/SymStore/SymbolLocatorSymStore.cpp

## Purpose
Implements a symbol locator for Microsoft SymStore layouts, primarily for PDB files referenced by PE/COFF modules. It reads `_NT_SYMBOL_PATH`, `_NT_ALT_SYMBOL_PATH`, and LLDB settings, searches local SymStore directories, downloads from HTTP/HTTPS SymStore servers, and caches downloaded files.

## Important APIs/data structures
`PluginProperties` exposes configured URLs, cache path, and optional TLS certificate fingerprint. `LookupEntry` holds a source plus optional cache override. Helpers parse `srv*` and `cache*` symbol-path entries, format RSDS UUID+age values into SymStore keys, validate PDB names for URL/file safety, fetch HTTP artifacts with `llvm::HTTPClient`, and move temporary downloads into a local SymStore cache.

## Control flow
Initialization registers only a symbol-file locator callback, initializes HTTP, and creates the default cache directory. Lookup requires a valid 20-byte UUID, enabled external lookup, and a non-empty PDB filename. It formats the SymStore key, constructs the global lookup order from environment paths and settings, and returns the first local or cached/downloaded file found. Environment parsing preserves implicit cache directives for subsequent `srv*` entries.

## Dependencies
Depends on LLDB module-list settings, plugin manager, filesystem, debugger warnings, args/options, logging, UUIDs, generated property includes, LLVM HTTP streaming, caching helpers, endian support, path utilities, and raw streams.

## Integration points
Registered as `symstore` in the symbol locator registry. It is used by symbol vendors, especially PE/COFF/PDB flows, through `PluginManager::LocateExecutableSymbolFile`.

## Risks
The implementation rejects unsafe PDB names and unsupported `symsrv*` interpreters. HTTP downloads use a fixed 60-second timeout. Cache selection depends on filesystem writability and may fall back to a system default. UUIDs must be 20-byte RSDS values; other IDs are ignored. Temporary download handling intentionally refuses to load an uncacheable temp file.

## Test/build signals
Tests should cover symbol path parsing, cache inheritance, local file lookup, HTTP 404 and 200 behavior, invalid PDB names, invalid TLS fingerprints, cache fallback, disabled external lookup, and 20-byte UUID validation.
