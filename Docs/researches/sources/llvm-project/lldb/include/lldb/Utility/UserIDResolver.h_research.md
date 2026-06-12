# Research: sources/llvm-project/lldb/include/lldb/Utility/UserIDResolver.h

## Purpose
Declares a resolver that maps numeric user and group IDs to names with optional caching.

## Important APIs/Data Structures
`UserIDResolver` declares `GetUserName`, `GetGroupName`, and virtual `DoGetUserName`/`DoGetGroupName`. It tracks `m_uid_cache` and `m_gid_cache` maps from ID to optional string result.

## Control Flow
Public lookups check caches, delegate misses to virtual resolver hooks, and store both successful names and negative results. Derived resolvers provide platform-specific lookup behavior.

## Dependencies
Uses `<map>`, `<optional>`, `<string>`, and fixed-width integer types.

## Integration Points
Used by file/process/platform views that display ownership information while avoiding repeated system calls.

## Risks
The cache can go stale if user/group databases change during a session. Negative caching means transient lookup failures may persist. Thread-safety is not expressed in the header.

## Test/Build Signals
Tests should cover cache hits, negative results, derived resolver calls, and user/group lookup separation.
