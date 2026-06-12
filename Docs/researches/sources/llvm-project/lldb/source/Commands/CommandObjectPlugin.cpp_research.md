# Research: sources/llvm-project/lldb/source/Commands/CommandObjectPlugin.cpp

## Purpose

`CommandObjectPlugin.cpp` implements LLDB's `plugin` command family. It loads plugin dylibs, lists registered plugins, and enables or disables managed plugins by namespace/name pattern and domain.

## Important APIs and Data Structures

- Top-level command: `CommandObjectPlugin`, a `CommandObjectMultiword` with `load`, `list`, `enable`, and `disable`.
- `CommandObjectPluginLoad` resolves a dylib path and calls `Debugger::LoadPlugin()`.
- Matching helpers: `ActOnMatchingPlugins()` and `SetEnableOnMatchingPlugins()`.
- Listing options: `PluginListCommandOptions` with JSON output and `PluginDomainKind`.
- Enable/disable options: `PluginDomainOptions`, shared by `CommandObjectPluginEnable` and `CommandObjectPluginDisable`.
- Plugin backend types and APIs include `PluginManager::GetPluginNamespaces()`, `RegisteredPluginInfo`, `PluginNamespace`, `MatchPluginName()`, `GetJSON()`, `PluginDomainKindToStr()`, namespace domain support predicates, and namespace enable callbacks.

## Control Flow

`plugin load` requires exactly one filename, resolves it with the filesystem, and asks the debugger to load it. `ActOnMatchingPlugins()` iterates all plugin namespaces and collects registered plugin infos whose namespace/name match the requested pattern, invoking a callback for each namespace with matches.

`plugin list` builds a pattern list, using an empty pattern to mean all plugins. In text mode it rejects non-global domains, iterates matches, and prints namespace names plus enabled markers and descriptions. In JSON mode it also only supports the global domain, merges `PluginManager::GetJSON()` objects for each pattern, and pretty-prints the combined JSON. If a pattern has no matches, it appends an error.

`plugin enable` and `plugin disable` share `DoPluginEnableDisable()`. They require at least one pattern, set initial success status, then call `SetEnableOnMatchingPlugins()` for each pattern. That helper handles two backend forms: namespaces that only support the global domain and namespaces with all-domain enable callbacks. It validates requested domain support, calls the relevant enable function, reports per-plugin errors, and prints the new enabled marker on success.

Argument completion for list/enable/disable uses the managed-plugin completion callback.

## Dependencies

This file depends on command parsing, generated option tables for plugin list/enable/disable, `Debugger`, `FileSpec`/`FileSystem`, `OptionArgParser`, LLVM JSON formatting, and `PluginManager` plugin registration, matching, JSON, and enablement APIs.

## Integration Points

The command group is LLDB's user-facing interface for plugin introspection and runtime enablement. It integrates with debugger plugin loading, plugin namespace metadata, managed-plugin completion, plugin-domain policy, and JSON output for tooling.

## Risks

Domain support is uneven: listing currently rejects non-global domains, while enable/disable can use namespace-specific all-domain callbacks where available. Error accumulation is mixed with success status; a command may set success early and then append errors for some patterns or plugins. Pattern matching across namespaces needs stable namespace/name semantics so ambiguous or broad patterns do not unintentionally affect multiple plugins. JSON listing merges objects by key, so duplicate namespace keys from multiple patterns can overwrite earlier entries.

## Test/Build Signals

Build signals include generated plugin option tables and availability of plugin-manager domain APIs. Behavioral signals include loading a valid/invalid dylib, listing all plugins and namespace-qualified plugins, JSON list output, managed-plugin completion, no-match diagnostics, global-domain enable/disable, rejected unsupported domains, namespace callback failures, and per-plugin enabled/disabled markers.
