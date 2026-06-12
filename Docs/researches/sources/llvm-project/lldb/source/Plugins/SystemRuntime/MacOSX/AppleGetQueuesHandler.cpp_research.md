# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetQueuesHandler.cpp

## Purpose
Implements `AppleGetQueuesHandler`, which calls libBacktraceRecording's `__introspection_dispatch_get_queues` from inside the inferior to enumerate dispatch queues with active or pending work. It returns the remote queue-info buffer pointer, size, and queue count to the MacOSX system runtime plugin.

## Important APIs/data structures
- Injected helper `__lldb_backtrace_recording_get_current_queues`.
- `GetQueuesReturnInfo`: queue buffer pointer, byte size, and count.
- `SetupGetQueuesFunction`: creates a C utility function and function caller, then writes call arguments.
- `GetCurrentQueues`: public call path that manages return buffer allocation and remote result extraction.
- Queue scope constant `2` in injected code requests `QUEUES_WITH_ANY_ITEMS`.

## Control flow
The public method validates that the thread is safe, prepares typed arguments, lazily allocates the shared return buffer, and requests setup of the injected function. After executing the function, it reads three 64-bit fields from the return buffer. The injected helper optionally deallocates a previous page, asks libBacktraceRecording for queues, and stores the resulting pointer/size/count.

## Dependencies
Uses LLDB expression utilities, Clang scratch types, process memory allocation/read APIs, and system runtime logging. The injected code depends on Mach `mach_vm_deallocate`, `mach_task_self`, and libBacktraceRecording's queue enumeration symbol.

## Integration points
`SystemRuntimeMacOSX::PopulateQueueList` calls this handler before falling back to thread-derived queue data. `PopulateQueuesUsingLibBTR` consumes the returned buffer and constructs LLDB `Queue` objects with labels, serial numbers, and work-item counts.

## Risks
The code creates a new `FunctionCaller` inside the setup lock on each setup call rather than only when the utility function is first created, so caller state is tied to the latest argument signature. The remote queue buffer must be freed later via the runtime's deferred page cleanup. Failures leave `queues_buffer_ptr` invalid and should cause the runtime to rely on thread queue metadata.

## Test/build signals
Built as part of `lldbPluginSystemRuntimeMacOSX`. Useful test signals include LLDB queue-list population on Darwin processes using libdispatch and log messages reporting queue buffer page, size, and count.
