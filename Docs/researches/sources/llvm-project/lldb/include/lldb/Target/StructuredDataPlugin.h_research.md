# Research: sources/llvm-project/lldb/include/lldb/Target/StructuredDataPlugin.h

## Purpose

`StructuredDataPlugin.h` defines the process-scoped plugin interface for asynchronous structured data delivered by debug monitors, such as runtime telemetry or platform-specific event dictionaries.

## Important APIs and Data Structures

- `StructuredDataPlugin` derives from `PluginInterface` and `enable_shared_from_this`.
- `SupportsStructuredDataType` lets process code route feature names such as `"darwin-log"` to the first plugin that claims support.
- `HandleArrivalOfStructuredData` consumes a dictionary object whose `"type"` key names the structured-data feature.
- `GetDescription` formats a received structured-data object for command-line display.
- `GetEnabled` reports per-feature enablement and defaults to plugin-provided behavior.
- `ModulesDidLoad` is an optional hook for reacting to new modules in the owning process.
- `InitializeBasePluginForDebugger` installs shared command infrastructure for structured-data plugins.

## Control Flow

A `Process` detects supported structured-data feature tags and asks registered plugins which one handles each tag. When the monitor sends an asynchronous structured-data dictionary, the process extracts the `"type"` value and dispatches the object to the mapped plugin instance. The plugin may broadcast structured-data events, and the debugger can later call `GetDescription` when it is safe to write to user streams.

## Dependencies

The header depends on the plugin interface, `StructuredData`, `Process`, `Debugger`, `ModuleList`, `Status`, `Stream`, weak/shared process pointers, and LLVM string references.

## Integration Points

Process plugins activate this interface when remote stubs advertise structured-data features. The command-line debugger listens for plugin-broadcast events and asks plugins to render descriptions. Module-load notifications let plugins adjust instrumentation or symbol-dependent behavior after `Process::ModulesDidLoad`.

## Risks

Routing assumes incoming data is a dictionary with a string `"type"` key; malformed monitor data can be dropped or mishandled by implementations. A plugin instance is tied to one process, so retaining stale process state after detach/destroy is risky. Formatting must avoid unsafe output timing, which is why display is delegated through debugger event handling.

## Test/Build Signals

Build signals include plugin implementations satisfying the pure virtual interface. Runtime signals include correct feature-to-plugin mapping, graceful handling of unknown or malformed structured-data types, debugger event delivery, formatted console output only when expected, and module-load hooks not regressing process load behavior.
