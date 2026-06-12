# Research: sources/llvm-project/lldb/source/Symbol/TypeSystem.cpp

## Purpose
Provides LLDB's base `TypeSystem` behavior and the `TypeSystemMap` cache used by modules and targets to obtain language-specific compiler type systems. Most `TypeSystem` virtual-like operations return conservative empty/default values here; concrete plugins supply real language behavior.

## Important APIs/data structures
`LanguageSet` wraps a small bit vector keyed by `LanguageType`. `TypeSystem::CreateInstance` dispatches through `PluginManager::GetTypeSystemCreateCallbacks()`. `TypeSystemMap` owns a mutex-protected map from `LanguageType` to `TypeSystemSP`, plus `m_clear_in_progress` to block lookup during finalization.

## Control flow
Creation tries plugin callbacks until one returns a non-null shared pointer. `TypeSystemMap::GetTypeSystemForLanguage` first checks an exact cache hit, then reuses an existing type system whose `SupportsLanguage` covers the requested language, then optionally invokes a creation callback and caches even null results. `Clear` snapshots the map, finalizes each unique type system once, then clears under lock.

## Dependencies
Depends on `PluginManager`, `CompilerType`, `UtilityFunction`, and `Language`. LLVM containers and `Expected` report cache failures.

## Integration points
Used by symbol files, targets, modules, expression evaluators, and formatter code that need `CompilerType` or declaration operations. Plugin registration defines actual type-system availability.

## Risks
Callbacks run outside most base logic, so plugin lifetime and shared ownership are critical. `ForEach` and `Clear` intentionally snapshot to avoid reentrant deadlocks. Caching null systems means later lookups report absence without retry unless the map is cleared.

## Test/build signals
Built through `lldbSymbol` rather than this file directly. Signals include type-system plugin tests, expression language support, formatter lookup, and teardown tests that exercise `Finalize` without duplicate calls.
