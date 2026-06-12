# Research: sources/llvm-project/lldb/include/lldb/Target/ProcessTrace.h

## Purpose
`ProcessTrace.h` defines the `ProcessTrace` plugin, a post-mortem `Process` implementation representing a defunct process loaded from trace data via the `trace load` command. It supplies process-like APIs for trace-backed inspection without supporting live execution.

## Important APIs/Data Structures
`ProcessTrace` inherits `PostMortemProcess`. Static plugin APIs include `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, and private `CreateInstance`.

Overrides include `CanDebug`, `DidAttach`, `GetDynamicLoader`, `GetSystemRuntime`, `GetPluginName`, `DoDestroy`, `RefreshStateAfterStop`, `WillResume`, `WarnBeforeDetach`, `ReadMemory`, `DoReadMemory`, `GetArchitecture`, `GetProcessInfo`, and `DoUpdateThreadList`.

## Control Flow
Plugin registration exposes the `"trace"` process plugin. A trace load path creates a `ProcessTrace`, attaches it to a target/listener, and populates process/thread/memory views from trace data rather than a live inferior. Attempts to resume fail through `WillResume`, while detach warnings are disabled because the session is post-mortem.

Memory reads are implemented by the plugin's trace/core-backed memory model rather than live process transport. Thread-list updates synthesize thread objects from trace metadata.

## Dependencies
The class depends on `PostMortemProcess`, `ConstString`, and `Status`. It also uses shared LLDB target types such as `TargetSP`, `ListenerSP`, `FileSpec`, `ArchSpec`, `DynamicLoader`, `SystemRuntime`, `ProcessInstanceInfo`, and `ThreadList`.

## Integration Points
`ProcessTrace` integrates with LLDB's plugin manager through the static create function, with the trace subsystem through trace-loaded process metadata, and with generic target/thread/frame code by presenting a `Process` interface despite the absence of live execution.

## Risks
The largest semantic risk is accidentally treating the process as live. Resume, dynamic loader, and runtime hooks deliberately return unsupported or null behavior. Memory and thread views may be incomplete depending on the trace data; consumers must tolerate missing live-only state.

## Test/Build Signals
Build checks should compile the process plugin with trace and post-mortem process support. Tests should load trace sessions, verify plugin selection/name, inspect architecture and process info, read available memory, enumerate trace threads, confirm resume is rejected, and confirm detach warnings are suppressed.
