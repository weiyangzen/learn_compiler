# Research: sources/llvm-project/lldb/unittests/Core/PluginManagerTest.cpp

## Purpose
This test verifies system-runtime plugin registration, unregistration, enable/disable state, ordering, name matching, and JSON reporting in `PluginManager`.

## Important APIs/data structures
It uses `PluginManager::RegisterPlugin`, `UnregisterPlugin`, `GetSystemRuntimeCreateCallbacks`, `GetSystemRuntimePluginInfo`, `SetSystemRuntimePluginEnabled`, `MatchPluginName`, `GetJSON`, `RegisteredPluginInfo`, `PluginNamespace`, and mock `SystemRuntimeCreateInstance` callbacks.

## Control flow
The fixture clears all registered system-runtime plugins before and after tests. Tests register three mock plugins, then verify callback order, removal behavior, info metadata, disabling without removal from info, re-enabling in original slots, idempotent enable/disable calls, nonexistent plugin handling, disabling all and re-enabling in different order while preserving original order, unregistering disabled plugins, unregister/re-register order changes, plugin-name pattern matching, and JSON output/filtering.

## Dependencies
The file depends on `lldb/Core/PluginManager.h`, LLDB system runtime callback types, LLVM JSON support through the API, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects plugin manager global state semantics used by LLDB plugin discovery and user-visible plugin controls.

## Risks
The tests intentionally clear global system-runtime plugin registration, so they must remain isolated from other tests in the same process. Mock callbacks return invalid pointer values for uniqueness; they must never be dereferenced.

## Test/build signals
Passing confirms plugin state transitions, callback ordering, matching rules, and JSON reporting remain stable.
