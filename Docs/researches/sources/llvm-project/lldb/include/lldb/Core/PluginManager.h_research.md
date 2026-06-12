# Research: sources/llvm-project/lldb/include/lldb/Core/PluginManager.h

## Purpose
`PluginManager.h` declares LLDB's central plugin registry. It provides initialization/termination hooks, registration/unregistration APIs, callback lookup, plugin enable/disable metadata, JSON reporting, autocomplete, and per-plugin settings creation.

## Important APIs/Data Structures
Macros define standard plugin initializer/terminator functions. `RegisteredPluginInfo` carries name, description, and enabled state. `PluginNamespace` describes plugin categories and supported enable domains. Callback bundles include instrumentation runtime, language runtime, object file/container, structured data, REPL, and trace exporter data. `PluginManager` exposes static APIs for ABI, architecture, disassembler, dynamic loader, JIT loader, emulator, OS, language, runtime, object file/container, platform, process, protocol, script, symbol, trace, unwind, memory history, type system, REPL, highlighter, and more.

## Control Flow
Plugins register category-specific create callbacks during initialization and unregister during termination. Consumers request callback lists or name-specific callbacks, then instantiate matching plugins. Settings and debugger initialization callbacks are invoked after debugger creation. Enable/disable commands use namespace metadata and plugin-info APIs.

## Dependencies
The header depends on architecture/type-system/statistics/settings/completion/status/file utilities, callback typedefs from `lldb-private-interfaces.h`, LLVM JSON, `Error`, containers, and `StringRef`.

## Integration Points
Every plugin-backed subsystem in this Core subset integrates here, including `Disassembler`, `EmulateInstruction`, `Highlighter`, and `ProtocolServer`. Module and symbol resolution use symbol-locator and object-file registration callbacks.

## Risks
This is a very broad ABI-like surface; adding a plugin category requires coordinated registration, callback lookup, info, enable/disable, settings, and autocomplete support. Domain-aware enablement differs between global-only and global/debugger/target plugins.

## Test/Build Signals
Tests should cover register/unregister pairs, duplicate handling, name-specific lookup, JSON filtering through `MatchPluginName`, enable/disable per namespace/domain, debugger initialization callbacks, and autocomplete.
