# Research: sources/llvm-project/lldb/source/Plugins/StructuredData/DarwinLog/StructuredDataDarwinLog.cpp

## Purpose
Implements LLDB's `darwin-log` structured data plugin for Apple targets. It registers the plugin, installs command-line controls under `plugin structured-data darwin-log`, parses user options, configures target processes for Darwin `os_log`/`os_activity` capture, formats incoming structured log events, and manages the launch-time/runtime hooks needed to enable logging after `libsystem_trace.dylib` initializes.

## Important APIs/data structures
`StructuredDataDarwinLog::Initialize`, `Terminate`, `CreateInstance`, `DebuggerInitialize`, `FilterLaunchInfo`, `ModulesDidLoad`, `HandleArrivalOfStructuredData`, `GetDescription`, and `EnableNow` are the core plugin entry points. The anonymous namespace defines `StructuredDataDarwinLogProperties`, `EnableOptions`, `EnableCommand`, `StatusCommand`, `BaseCommand`, `FilterRule`, `RegexFilterRule`, and `ExactMatchFilterRule`. Global state includes `s_is_explicitly_enabled` and a per-`Debugger` `OptionsMap` keyed by weak debugger pointers. Structured configuration is serialized as `StructuredData::Dictionary` with `enabled`, `source-flags`, `filter-fall-through-accepts`, and optional `filter-rules`.

## Control flow
Initialization registers filter operations and the structured data plugin with `PluginManager`. Debugger initialization installs the subcommand tree and creates global plugin settings. `EnableCommand::DoExecute` updates sticky enable state, stores parsed options, finds the active process, optionally adds an init-completion breakpoint, builds structured configuration, and calls `Process::ConfigureStructuredData`. Launch filtering runs before process launch, checks Apple vendor/debug launch/enable state, parses auto-enable options when needed, and sets or removes environment variables such as `OS_ACTIVITY_MODE`, `OS_ACTIVITY_DT_MODE`, and `IDE_DISABLED_OS_ACTIVITY_DT_MODE`.

Runtime enablement is guarded by module load events. `ModulesDidLoad` waits for `libsystem_trace.dylib`, adds an internal `_libtrace_init` breakpoint, and calls `EnableNow` for already-initialized attached processes. The breakpoint callback queues a `ThreadPlanCallOnFunctionExit`; when the traced init function returns, `EnableNow` reconfigures structured data capture. Incoming payloads are validated by type, optionally broadcast, and later formatted by `GetDescription`, `DumpHeader`, `DumpTimestamp`, and `HandleDisplayOfEvent`.

## Dependencies
The implementation depends on LLDB debugger, interpreter, process, target, breakpoint, thread-plan, structured data, stream, property, logging, and plugin-manager APIs. It also uses `llvm::StringMap`, `llvm::StringRef`, `RegularExpression`, `OptionArgParser`, and generated property includes from `StructuredDataDarwinLogProperties.td`.

## Integration points
The file integrates with LLDB plugin registration, the command interpreter, process launch filtering, structured data transport, target module-load notifications, breakpoint callbacks, and debugger settings. It expects the process plugin/monitor to understand `ConfigureStructuredData("DarwinLog", config)` and to emit structured dictionaries with `type: DarwinLog` and an `events` array.

## Risks
The plugin carries global sticky state and per-debugger option cache; stale options or debugger lifetime issues can affect later processes. Filter parsing is space-delimited and may mishandle malformed rules, especially if no operation argument is present. The `_libtrace_init` hook is Darwin-private and dependent on `libsystem_trace.dylib` naming and availability. `EnableNow` reports an error even after a successful `RunEnableCommand` path because the error report is outside the failure branch, which is a behavior worth reviewing. Timestamp rendering assumes monotonic event timestamps relative to the first event.

## Test/build signals
Build coverage comes through the DarwinLog plugin target that consumes this source and the generated property headers. Useful runtime signals include successful registration of `plugin structured-data darwin-log`, correct parsing of `enable` options and filters, launch environment changes for Apple targets, setting/removing the internal `_libtrace_init` breakpoint, successful `ConfigureStructuredData`, event broadcasting, and formatted output from `GetDescription`.
