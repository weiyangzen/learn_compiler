# Research: sources/llvm-project/lldb/source/Target/SystemRuntime.cpp

## Purpose
`SystemRuntime.cpp` implements the base system-runtime plugin discovery and default behavior. System runtime plugins model platform/runtime features that can provide extended backtraces or react to process lifecycle and module-load events.

## Important APIs and Data Structures
- `SystemRuntime::FindPlugin` iterates registered system-runtime create callbacks and returns the first non-null plugin instance.
- `SystemRuntime` derives from `Runtime`, stores a process pointer through the base, and owns `m_types`, the vector of extended backtrace type names.
- Lifecycle hooks include `DidAttach`, `DidLaunch`, `Detach`, and `ModulesDidLoad`.
- Extended-backtrace APIs include `GetExtendedBacktraceTypes` and `GetExtendedBacktraceThread`.

## Control Flow
Plugin discovery asks `PluginManager::GetSystemRuntimeCreateCallbacks()` for all registered callbacks, constructs a temporary `unique_ptr` from each callback result, and releases the first valid instance to the caller. If every callback returns null, discovery returns null.

The base constructor initializes `Runtime` and an empty type vector. The default lifecycle and module-load hooks do nothing. The default extended-backtrace type list is empty, and the default extended-backtrace thread lookup returns an empty `ThreadSP`.

## Dependencies
The file depends on `SystemRuntime`, `Runtime`, `PluginManager`, `Process`, `ModuleList`, `ThreadSP`, `ConstString`, and LLDB private type definitions.

## Integration Points
Processes can call `SystemRuntime::FindPlugin` to attach the first runtime plugin that recognizes them. Derived plugins override lifecycle hooks to observe attach/launch/detach and module-load events, populate `m_types`, and return synthetic or extended backtrace threads for supported runtime categories.

## Risks
Discovery order is determined by plugin registration order, and only the first non-null plugin is used. The raw pointer return from `FindPlugin` transfers ownership to the caller after releasing a `unique_ptr`, so callers must manage lifetime correctly. The base class is intentionally inert; forgetting to override a hook or populate extended backtrace types results in silent no-op behavior.

## Test/Build Signals
Build coverage requires PluginManager and Target runtime headers. Tests should cover plugin discovery order, null callbacks, ownership of returned instances, lifecycle hook dispatch in derived plugins, module-load hook dispatch, empty default extended-backtrace types, and derived `GetExtendedBacktraceThread` behavior for supported type names.
