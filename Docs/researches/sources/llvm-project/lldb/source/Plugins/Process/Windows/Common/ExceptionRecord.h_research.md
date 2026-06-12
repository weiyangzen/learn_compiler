# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ExceptionRecord.h

## Purpose
`ExceptionRecord.h` defines a compact LLDB-side representation of Windows exception records. It copies stable fields out of live debug-event or minidump exception structures so process code can reason about exception code, address, thread, continuability, and arguments.

## Important APIs/data structures
- `ExceptionRecord(const EXCEPTION_RECORD &, lldb::tid_t)` copies data from a live Windows debug exception.
- `ExceptionRecord(const MINIDUMP_EXCEPTION &, lldb::tid_t)` supports minidump-style exception records.
- Accessors expose `GetExceptionCode`, `IsContinuable`, `GetExceptionAddress`, `GetThreadID`, and `GetExceptionArguments`.
- Internal state is `DWORD m_code`, `bool m_continuable`, `lldb::addr_t m_exception_addr`, `lldb::tid_t m_thread_id`, and `std::vector<ULONG_PTR> m_arguments`.

## Control flow
Construction is eager and copies only the data LLDB needs. The nested `EXCEPTION_RECORD::ExceptionRecord` pointer is intentionally ignored because it may reference debuggee address space and can cause access violations if dereferenced from the debugger.

## Dependencies
The header depends on Win32 definitions, LLDB forward/types headers, `dbghelp.h` for `MINIDUMP_EXCEPTION`, and standard containers.

## Integration points
`DebuggerThread::HandleExceptionEvent` creates these objects and passes them to `IDebugDelegate::OnDebugException`. `ProcessDebugger` and `NativeProcessWindows` inspect the copied fields to identify loader breakpoints, software breakpoints, single-step events, watchpoints, and second-chance exceptions.

## Risks
`m_continuable` treats only zero `ExceptionFlags` as continuable, matching the simple Windows convention but not exposing individual flag bits. Argument width follows `ULONG_PTR`, so minidump and WoW64 interpretation must be handled carefully by consumers. Nested exception data is intentionally unavailable.

## Test/build signals
Tests should verify exception-code propagation for breakpoints, single-step, access violations, and minidumps. Build coverage must include configurations where both Windows debug APIs and DbgHelp minidump structures are available.
