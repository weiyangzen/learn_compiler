# Research: sources/llvm-project/lldb/include/lldb/Target/ModuleCache.h

## Purpose
`ModuleCache.h` declares a cache for remote or platform modules. It can retrieve an existing cached module, download a missing binary and symbol file, and remember loaded modules by cache key.

## Important APIs/Data Structures
`ModuleCache` defines `ModuleDownloader` and `SymfileDownloader` callback types. The public `GetAndPut` method accepts a root cache directory, hostname, `ModuleSpec`, downloader callbacks, output `ModuleSP`, and creation flag. Private `Put` stores a downloaded temporary file at its target cache path, and `Get` looks up or creates cached modules. `m_loaded_modules` maps strings to weak module pointers.

## Control Flow
`GetAndPut` first attempts to resolve a module from the cache. If absent, it uses caller-supplied downloaders, places the result into the cache layout, and returns a module shared pointer. Weak pointers avoid keeping modules alive solely because they were cached.

## Dependencies
The header depends on module specs, file specs, status objects, function callbacks, and an unordered map through included declarations. Its comments describe both UUID-based and sysroot-style cache views.

## Integration Points
`Platform` owns a `ModuleCache` and uses it while resolving shared modules for remote targets. Locate-module callbacks and platform download hooks can bypass or feed this cache.

## Risks
Cache key construction must distinguish hostnames, UUIDs, paths, and architectures. Weak module entries can expire and require reloading. Failed or partial downloads must not be promoted into stable cache paths. Symbol-file download errors need clear propagation.

## Test/Build Signals
Tests should cover cache hit/miss behavior, `did_create_ptr`, downloader failures, symbol downloader failures, expired weak entries, and path layout for hostname/UUID/sysroot views.
