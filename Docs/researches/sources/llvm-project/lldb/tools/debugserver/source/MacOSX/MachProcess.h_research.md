# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/MachProcess.h

## Purpose
`MachProcess.h` declares debugserver's central Darwin process-control class. It coordinates launching, attaching, resuming, signaling, memory access, breakpoints/watchpoints, exception handling, thread state, profiling, dyld image discovery, shared-cache reporting, stdio capture, and genealogy/activity data.

## Important APIs and Data Structures
- Mach-O metadata structs: `mach_o_segment`, `mach_o_information`, and `binary_image_information`.
- Launch/attach APIs: `AttachForDebug`, `LaunchForDebug`, `ForkChildForPTraceDebugging`, `PosixSpawnChildForPTraceDebugging`, and board/SpringBoard variants under feature macros.
- Control APIs: `Resume`, `Signal`, `Interrupt`, `Kill`, `Detach`, `ReadMemory`, and `WriteMemory`.
- Breakpoint/watchpoint APIs manage `DNBBreakpointList` instances.
- Exception APIs include `ExceptionMessageReceived`, `ExceptionMessageBundleComplete`, and private reply/resume helpers.
- Thread APIs expose register access, state sync, QoS, pthread/dispatch queue addresses, and stopped reason reporting.
- Image and dyld APIs return `JSONGenerator::ObjectSP` for library/shared-cache/dyld process-state information.
- Profiling APIs manage asynchronous profile collection and retrieval.
- Private state includes Mach task, thread list, exception messages, events, mutexes, callbacks, dyld SPI function pointers, and process flags.

## Control Flow
The class lifecycle begins with launch or attach, which establishes a process id, task port, exception handling, stdio, and thread state. Resume stores a `DNBThreadResumeActions` plan and drives private resume behavior. Exception messages are accumulated, translated into thread stop reasons, replied to, and used to update process events/state. Lazy subsystems such as genealogy and dyld image information are queried on demand from process/task state.

## Dependencies
The header includes CoreFoundation, Mach-O, Mach, optional, pthread, signal, UUID, vector, and many debugserver headers: breakpoints, defs, errors, resume actions, genealogy, JSON generation, Mach exception/task/thread/memory, pthread synchronization wrappers, RNB context, and thread info.

## Integration Points
This is the integration hub for the listed files. It uses `DNBThreadResumeActions` for resume plans, `MachException` for stop handling, `Genealogy` for activity info, and `JSONGenerator` for structured library and dyld responses. It also exposes callbacks for symbol lookup and executable image info supplied by higher-level debugserver code.

## Risks
- The class has broad responsibilities and many mutable fields guarded by different mutexes/events; correctness depends on consistent locking in implementation files outside this subset.
- Many APIs expose raw pointers, Mach ports, file descriptors, and callback batons, so ownership and lifetime must be carefully managed by callers.
- Feature-macro branches for BKS, FBS, and SpringBoard create platform-dependent behavior.
- Dyld SPI function pointers are raw and must be resolved and checked before use in implementation.
- Several inline getters return raw internal state or mutable references, which can bypass class invariants.

## Test and Build Signals
Build signals include Darwin-only frameworks, Mach headers, feature-macro combinations, and all included debugserver support headers. Integration tests should exercise attach/launch, resume/interrupt/stop, exception reply, memory read/write, breakpoint/watchpoint lifecycle, thread register access, dyld JSON generation, profiling thread cancellation, stdio capture, and genealogy lookup.
