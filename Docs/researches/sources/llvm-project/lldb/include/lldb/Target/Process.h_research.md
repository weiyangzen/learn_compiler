# Research: sources/llvm-project/lldb/include/lldb/Target/Process.h

## Purpose
`Process.h` defines LLDB's central process debugging abstraction. It is both a plugin interface and a high-level coordinator for launching, attaching, resuming, halting, detaching, destroying, reading and writing target memory, installing breakpoints/watchpoints, tracking threads and queues, routing process events, loading runtime plugins, and exposing trace, core-file, structured-data, and memory-tagging capabilities.

The header also defines supporting process state classes: `ProcessProperties` for user-facing process settings, `ProcessAttachInfo` for attach options, `ProcessModID` for stop/resume/memory invalidation IDs, nested event/action helpers, and `UtilityFunctionScope` for marking utility-function execution.

## Important APIs/Data Structures
`Process` inherits `std::enable_shared_from_this<Process>`, `ProcessProperties`, `Broadcaster`, `ExecutionContextScope`, and `PluginInterface`. Subclasses must implement core plugin hooks such as `CanDebug`, `DoDestroy`, `RefreshStateAfterStop`, `DoUpdateThreadList`, and `DoReadMemory`.

Lifecycle APIs include `Launch`, `LoadCore`, `Attach`, `ConnectRemote`, `Resume`, `ResumeSynchronous`, `Halt`, `Detach`, `Destroy`, `Signal`, `SetExitStatus`, `IsAlive`, `IsLiveDebugSession`, and plugin hook pairs such as `WillLaunch`/`DoLaunch`/`DidLaunch`, `WillResume`/`DoResume`/`DidResume`, and `WillDetach`/`DoDetach`/`DidDetach`.

Memory APIs include `ReadMemory`, `ReadMemoryFromInferior`, `ReadMemoryRanges`, `ReadMemoryInChunks`, typed readers for C strings, integers, pointers, `WriteMemory`, `WriteMemoryPrivate`, `AllocateMemory`, `CallocateMemory`, `DeallocateMemory`, `ReadModuleFromMemory`, memory region queries, invalid memory ranges, memory tagging APIs, and address-fixing APIs for code/data/highmem masks.

Breakpoint/watchpoint APIs include `CreateBreakpointSite`, `EnableSoftwareBreakpoint`, `DisableSoftwareBreakpoint`, `ExecuteBreakpointSiteAction`, delayed breakpoint cache support, watchpoint enable/disable, and hardware capability queries via register contexts or process overrides.

Event and state APIs include public broadcast bits, private state control bits, `ProcessEventData`, `GetNextEvent`, `WaitForProcessToStop`, hijacking/restoring process events, `HandleProcessStateChangedEvent`, private-state thread helpers, and `NextEventAction`/`AttachCompletionHandler`.

Stateful members include `m_thread_list`, `m_thread_plans`, `m_extended_thread_list`, `m_queue_list`, `m_breakpoint_site_list`, `m_watchpoint_resource_list`, runtime/plugin pointers, stdio/profile buffers, memory caches, pre-resume callbacks, structured-data plugin map, private-state thread state, and delayed breakpoint state.

## Control Flow
High-level process control uses template-method style flow. Public operations validate shared process state, call a `Will*` hook, delegate target-specific behavior to `Do*`, then run `Did*` hooks and event/state bookkeeping. `Resume` coordinates thread run states, delayed breakpoints, pre-resume callbacks, run locks, and private resume; `Halt`, `Detach`, and `Destroy` similarly centralize common behavior while leaving transport-specific work to subclasses.

Event flow is split between private and public state. The private state thread consumes process monitor events, calls `HandlePrivateEvent`, applies `ShouldBroadcastEvent`, handles next-event actions, updates public/private state, and broadcasts or suppresses events depending on whether stops are public, private, restarted, or interrupted.

Memory flow routes public reads through cache and breakpoint-opcode filtering, while `ReadMemoryFromInferior` bypasses cache and calls subclass `DoReadMemory`. Writes maintain breakpoint traps and bump memory modification IDs. Allocation, module loading, memory tags, and region lookup wrap optional subclass hooks with generic validation and errors.

Thread and queue flow updates concrete thread lists through `DoUpdateThreadList`, overlays OS-plugin threads and thread plan state, and refreshes libdispatch queues lazily per stop ID through `UpdateQueueListIfNeeded`.

## Dependencies
This header depends broadly on LLDB core, breakpoint, host, symbol, target, utility, and LLVM support types. Important included dependencies are `BreakpointSite`, `StopPointSiteList`, `WatchpointResource`, `LoadedModuleInfoList`, `PluginInterface`, `ThreadedCommunication`, `UserSettingsController`, `ProcessLaunchInfo`, `ProcessRunLock`, `ObjectFile`, `SaveCoreOptions`, `CoreFileMemoryRanges`, `ExecutionContextScope`, `InstrumentationRuntime`, `Memory`, `MemoryTagManager`, `QueueList`, `ThreadList`, `ThreadPlanStack`, `Trace`, `AddressableBits`, `ArchSpec`, `Broadcaster`, `Event`, `Listener`, `ProcessInfo`, `StructuredData`, and trace packet structures.

It also uses LLVM containers, errors, JSON-facing trace types, threading primitives, and version tuples. Many class names are forward-declared through `lldb-private.h`; the concrete implementations live in process plugins, dynamic loaders, runtimes, OS plugins, ABI plugins, and target/thread/frame code.

## Integration Points
Process plugins subclass `Process` to implement local, remote, post-mortem, scripted, or trace-backed debugging. `Target` owns a process instance and asks `FindPlugin` to create one. `Thread`, `StackFrame`, `RegisterContext`, `DynamicLoader`, `SystemRuntime`, `LanguageRuntime`, `OperatingSystem`, `JITLoader`, `InstrumentationRuntime`, and `Trace` all attach to this abstraction.

Debugger frontends observe the public broadcaster bits for state, stdout/stderr, async profile data, interrupts, and structured data. Synchronous operations use listener hijacking names for attach, launch, and resume. Platform and remote stubs integrate through launch/attach info, module retrieval, memory access, loaded library metadata, and trace packet APIs.

## Risks
The class has high concurrency risk: public/private state, run locks, event hijacking, stdio threads, thread-list updates, and selected stop events must stay in strict order. Regressions can deadlock frontends or lose process stop events.

Cache invalidation is sensitive. `ProcessModID` must bump stop/resume/memory IDs correctly, especially around user expressions and utility functions, or stale stack/register/memory data can be shown. Breakpoint opcode filtering and delayed breakpoint flushing can corrupt inferior memory if action order is wrong.

Subclass contract risk is high because many default hooks return "unsupported"; plugin implementers must know which methods are mandatory and which generic methods expect subordinate hooks. Address masks and memory tagging are architecture-sensitive and can silently mis-handle pointer metadata if incorrectly configured.

## Test/Build Signals
Build signals are C++ header compatibility across many LLDB libraries and plugins; this header is included widely, so include cycles and ABI-visible signature changes are high impact. Compile checks should cover process plugins, target/thread code, gdb-remote support, trace support, and API bindings.

Behavioral tests should exercise launch/attach/resume/halt/detach/destroy, private/public stop event ordering, synchronous listener hijacks, memory reads/writes with breakpoints installed, delayed breakpoints, watchpoints, dynamic library loading, thread list refresh, queue list refresh, async stdio/profile data, structured-data routing, trace operations, core-save range selection, memory tags, and expression/utility-function stop ID behavior.
