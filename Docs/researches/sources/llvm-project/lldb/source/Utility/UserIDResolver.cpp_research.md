# Research: sources/llvm-project/lldb/source/Utility/UserIDResolver.cpp

## Purpose
Implements cached user/group name resolution plumbing and a no-op resolver. It lets LLDB display names for numeric IDs while centralizing cache behavior.

## Important APIs/Data Structures
`UserIDResolver::Get` takes an ID, cache map, and resolver member function pointer. It returns an optional `StringRef` into cached storage. `UserIDResolver::GetNoopResolver` returns a managed static resolver whose user/group lookups always fail.

## Control Flow
`Get` locks `m_mutex`, inserts a null cache entry if absent, invokes the supplied `DoGet*` resolver only for new IDs, and returns a `StringRef` when the cached optional contains a string. The no-op resolver overrides `DoGetUserName` and `DoGetGroupName` to return nullopt.

## Dependencies
Uses `UserIDResolver.h`, LLVM `ManagedStatic`, optional, mutex, and LLVM string refs.

## Integration Points
`ProcessInfo.cpp` uses a resolver when formatting process owners. Platform-specific resolvers can inherit from this base and reuse the cache method.

## Risks
Returned `StringRef` points into cache-owned strings; callers must not outlive the resolver. Negative lookup results are cached as nullopt, so transient resolver failures can persist for that resolver instance.

## Test/Build Signals
Tests should cover cache hits avoiding repeated lookup, negative caching, thread-safe access, no-op behavior, and returned names remaining stable across repeated calls.
