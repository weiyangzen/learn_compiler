# Research: sources/llvm-project/lldb/source/Target/ModuleCache.cpp

## Purpose
Implements a filesystem-backed cache for downloaded target modules and optional symbol files, keyed by UUID and exposed through host-specific sysroot hard links.

## Important APIs/data structures
Cache layout uses `.cache/<uuid>/`, `.lock/<uuid>`, temporary download names, and `.sym` symbol-file suffixes. `ModuleLock` wraps `LockFile` on a per-UUID file. `ModuleCache` tracks weak loaded modules by UUID string.

## Control flow
`GetAndPut` creates the UUID directory, locks the UUID, tries `Get`, downloads to a temp file on miss, renames into the cache via `Put`, creates host sysroot hard links, then loads the shared module. It separately tries to download and cache a symbol file; symbol-file failure is non-fatal after module success. Decrement/delete helpers remove sysroot links and delete cache directories only when hard-link counts show no other hosts refer to the module.

## Dependencies
Uses `Module`, `ModuleList`, `ModuleSpec`, `FileSystem`, `File`, `LockFile`, LLVM filesystem utilities, and `FileRemover`.

## Integration points
Used by platform/process code that downloads remote modules into a local cache and then asks `ModuleList::GetSharedModule` to load them.

## Risks
Hard-link behavior and link counts are filesystem-dependent. Hostnames and paths must be escaped enough to avoid illegal names. Lock acquisition failures prevent safe concurrent cache updates. Size validation catches incomplete cached modules but not all corruption.

## Test/build signals
Signals include remote module cache tests, concurrent download locking tests, symbol-file cache tests, and filesystem/link behavior tests.
