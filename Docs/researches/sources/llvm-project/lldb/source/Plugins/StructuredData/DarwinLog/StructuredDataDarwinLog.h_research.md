# Research: sources/llvm-project/lldb/source/Plugins/StructuredData/DarwinLog/StructuredDataDarwinLog.h

## Purpose
Declares the `StructuredDataDarwinLog` LLDB structured data plugin class. The class exposes plugin lifecycle hooks, process/event callbacks, and private helpers for enabling Darwin log collection and formatting structured log events.

## Important APIs/data structures
The class derives from `StructuredDataPlugin` and overrides `GetPluginName`, `SupportsStructuredDataType`, `HandleArrivalOfStructuredData`, `GetDescription`, `GetEnabled`, and `ModulesDidLoad`. Static APIs include `Initialize`, `Terminate`, `GetStaticPluginName`, and `IsEnabled` declaration. Private static helpers include `CreateInstance`, `DebuggerInitialize`, `InitCompletionHookCallback`, and `FilterLaunchInfo`. Private instance helpers include `SetEnabled`, `AddInitCompletionHook`, `DumpTimestamp`, `DumpHeader`, `HandleDisplayOfEvent`, and `EnableNow`.

Persistent state is held in `m_recorded_first_timestamp`, `m_first_timestamp_seen`, `m_is_enabled`, `m_added_breakpoint_mutex`, `m_added_breakpoint`, and `m_breakpoint_id`. `sddarwinlog_private::EnableCommand` is a friend so command execution can directly set plugin state and add the runtime hook.

## Control flow
The header lays out a plugin that is created per process through `CreateInstance`. Process lifecycle calls enter through `ModulesDidLoad` and launch filtering enters through `FilterLaunchInfo`. User commands and auto-enable paths eventually call `SetEnabled`, `AddInitCompletionHook`, and `EnableNow`. Structured events enter through `HandleArrivalOfStructuredData`; command-line or client presentation flows through `GetDescription`, which uses the timestamp/header/event display helpers.

## Dependencies
The header includes `lldb/Target/StructuredDataPlugin.h` and `<mutex>`, then relies on forward declarations or included LLDB types for `Process`, `ModuleList`, `Status`, `Stream`, `Debugger`, `Target`, `ProcessLaunchInfo`, and `StoppointCallbackContext`.

## Integration points
This declaration is the contract between the DarwinLog implementation, LLDB's structured data plugin manager, command implementation, process launch filtering, and module-load notification plumbing. It also defines the static plugin name `darwin-log`, while the transported structured data type is implemented in the `.cpp` as `DarwinLog`.

## Risks
The class exposes only a minimal public API, so most behavior is hidden in the implementation. Breakpoint state is protected by a mutex, but enable state and timestamp state are simple fields and rely on LLDB's calling model for safety. The declared `IsEnabled` needs an implementation elsewhere or this header/API can drift from the source file.

## Test/build signals
Compilation validates that all overridden virtual methods match `StructuredDataPlugin`. Runtime signals include successful plugin instantiation for Apple processes, `GetEnabled` reflecting command state, and destructor cleanup removing the internal breakpoint identified by `m_breakpoint_id`.
