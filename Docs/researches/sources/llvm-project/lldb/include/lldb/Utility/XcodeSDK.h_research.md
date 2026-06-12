# Research: sources/llvm-project/lldb/include/lldb/Utility/XcodeSDK.h

## Purpose
Declares LLDB's representation of Apple SDK identities and helpers for deriving SDK names, paths, and versions.

## Important APIs/Data Structures
`XcodeSDK` stores SDK type and version information, exposes constructors from strings/triples, comparison, validity checks, `GetName`, `GetType`, `GetVersion`, path resolution helpers, and SDK string parsing.

## Control Flow
Callers build an SDK descriptor from target triples, explicit SDK strings, or filesystem paths, then query normalized names/versions or locate SDK roots through host/toolchain support.

## Dependencies
Depends on `FileSpec`, LLDB forward declarations, LLVM `StringRef`, `Triple`, and `VersionTuple`.

## Integration Points
Used by Darwin platform, module, and compiler invocation code to choose system SDKs and locate platform resources.

## Risks
Apple SDK naming conventions change over time, so parser mappings can stale. Host-only assumptions may not hold for remote targets. Version normalization must preserve enough detail for cache keys.

## Test/Build Signals
Tests should cover known SDK names, simulator/device distinctions, path parsing, invalid names, triple-derived defaults, and version comparisons.
