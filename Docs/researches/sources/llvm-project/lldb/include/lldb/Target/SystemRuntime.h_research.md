# Research: sources/llvm-project/lldb/include/lldb/Target/SystemRuntime.h

## Purpose

`SystemRuntime.h` defines the plugin interface for runtime libraries that can enrich process and thread state, especially thread-origin backtraces, libdispatch queue information, pending queue items, and expression-call safety decisions.

## Important APIs and Data Structures

- `SystemRuntime` derives from `Runtime` and `PluginInterface`.
- `FindPlugin` locates a runtime plugin for a `Process`; lifecycle hooks include `DidAttach`, `DidLaunch`, `ModulesDidLoad`, and `Detach`.
- Extended backtrace APIs include `GetExtendedBacktraceTypes`, `GetExtendedBacktraceThread`, and `GetExtendedBacktraceForQueueItem`.
- Queue APIs include `PopulateQueueList`, `GetQueueNameFromThreadQAddress`, `GetQueueIDFromThreadQAddress`, `GetLibdispatchQueueAddressFromThreadQAddress`, `GetQueueKind`, `PopulatePendingItemsForQueue`, and `CompleteQueueItem`.
- Debug protocol and safety hooks include `AddThreadExtendedInfoPacketHints` and `SafeToCallFunctionsOnThisThread`.
- `m_types` stores supported extended-backtrace type names.

## Control Flow

After process attach or launch, LLDB can instantiate a system-runtime plugin and let it install breakpoints or inspect runtime modules. On stops, queue and thread-origin queries call into the plugin to populate `QueueList`, queue items, or history threads. When LLDB considers an inferior function call, it asks the runtime whether the selected thread is safe for function execution.

## Dependencies

The header depends on module lists, plugin interfaces, `QueueItem`, `QueueList`, `Runtime`, `ConstString`, `StructuredData`, public/private LLDB types, `Process`, `Thread`, and queue identifiers.

## Integration Points

`Process` owns runtime plugins and forwards module lifecycle events. `Thread` uses runtime data for extended backtraces, queue metadata, and `SafeToCallFunctions`. Queue display and libdispatch integration use the queue population and completion methods.

## Risks

Runtime plugins often read inferior memory and install breakpoints, so stale module state or detach cleanup bugs can affect the debuggee. Queue addresses may be reused and must not be treated as unique IDs. Incorrect `SafeToCallFunctionsOnThisThread` results can make expression evaluation unsafe on runtime-managed threads.

## Test/Build Signals

Build signals include runtime plugin subclasses compiling against the full virtual interface. Runtime signals include correct extended-backtrace type ordering, populated queue lists on stopped processes, accurate queue names/IDs/kinds from dispatch addresses, safe detach cleanup, and expression evaluation refusing unsafe runtime states.
