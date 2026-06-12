# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/AppleGetQueuesHandler.h

## Purpose
Declares the persistent utility-function wrapper that obtains the current libdispatch queue list from libBacktraceRecording. It provides a narrow result type while documenting the ownership and deallocation contract for returned inferior memory.

## Important APIs/data structures
- `GetQueuesReturnInfo`: remote queue-info buffer pointer, buffer size, and queue count.
- `GetCurrentQueues(Thread &, lldb::addr_t page_to_free, uint64_t page_to_free_size, Status &)`: main API.
- `Detach()`: cleanup entry point for the LLDB-owned return buffer.
- Private `SetupGetQueuesFunction`, static injected source fields, cached utility function, and mutex-protected return buffer.

## Control flow
Callers request queue enumeration through `GetCurrentQueues`; the implementation handles utility-function setup and writes a return buffer plus optional old page information into inferior memory. The caller receives a pointer/size/count tuple and is expected to parse the queue records elsewhere.

## Dependencies
Depends on LLDB process/thread/value/expression declarations, `Status`, `CompilerType`, public LLDB address types, and standard mutex support.

## Integration points
The class is embedded in `SystemRuntimeMacOSX` and is the primary queue discovery path when libBacktraceRecording is present. Returned records are parsed according to libBacktraceRecording version/offset symbols read by the runtime.

## Risks
The result uses `LLDB_INVALID_ADDRESS` as the failure sentinel, but a zero pointer is also treated as unusable by consumers. The header exposes no RAII wrapper for the returned inferior allocation, so cleanup is an external protocol.

## Test/build signals
Build coverage comes through the MacOSX system runtime plugin target. Runtime validation is queue enumeration in LLDB on Apple platforms and absence of leaked inferior pages across repeated queue-list refreshes.
