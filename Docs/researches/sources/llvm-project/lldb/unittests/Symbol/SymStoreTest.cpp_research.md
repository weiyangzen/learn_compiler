# Research: sources/llvm-project/lldb/unittests/Symbol/SymStoreTest.cpp

## Purpose
This file tests parsing of Windows-style symbol path environment strings by `SymbolLocatorSymStore`.

## Important APIs/Data Structures
It uses `SymbolLocatorSymStore::ParseEnvSymbolPaths`, `SymbolLocatorSymStore::LookupEntry`, and `GetSystemDefaultCachePath`. Tests extract either `LookupEntry::source` or optional `LookupEntry::cache` values.

## Control Flow
`ParseEnvSymbolPaths_Srv` checks local paths, semicolon-separated paths, `srv*` symbol servers, explicit server caches, unsupported custom `symsrv*` implementations, and partially invalid specs. `ParseEnvSymbolPaths_Cache` checks absence of caches, explicit server caches, implicit `cache*` prefixes, default cache fallback, unsupported custom symbol servers, and invalid spec recovery.

## Dependencies
Dependencies include the SymStore symbol locator plugin and GoogleTest.

## Integration Points
The parser feeds LLDB's symbol-server lookup configuration, especially on Windows and environments using `_NT_SYMBOL_PATH`-style values.

## Risks
The tests validate parsed strings only, not actual symbol downloads or filesystem cache behavior. Path syntax is Windows-oriented and may need care when run on non-Windows hosts.

## Test/Build Signals
Passing tests signal that SymStore environment parsing preserves source and cache semantics for supported forms and ignores unsupported custom implementations.
