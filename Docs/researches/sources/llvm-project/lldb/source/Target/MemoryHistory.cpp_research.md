# Research: sources/llvm-project/lldb/source/Target/MemoryHistory.cpp

## Purpose
Provides plugin discovery for memory-history providers associated with a process.

## Important APIs/data structures
`MemoryHistory::FindPlugin` iterates memory-history creation callbacks and returns the first non-null `MemoryHistorySP`.

## Control flow
The function performs a simple ordered plugin search through `PluginManager::GetMemoryHistoryCreateCallbacks()`, passing the process shared pointer to each callback.

## Dependencies
Depends on `PluginManager`, `ProcessSP`, and memory-history plugin interfaces.

## Integration points
Used by commands or APIs that need allocator/history diagnostics, such as sanitizer-backed memory-history support.

## Risks
Only the first matching plugin is returned. Absence of registered callbacks silently yields an empty shared pointer.

## Test/build signals
Signals include memory-history plugin registration tests and command/API tests that expect a provider for supported runtimes.
