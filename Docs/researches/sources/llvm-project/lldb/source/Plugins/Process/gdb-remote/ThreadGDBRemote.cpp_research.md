# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/ThreadGDBRemote.cpp

## Purpose
Implements the gdb-remote thread object, including queue metadata access, resume packet contribution, register-context creation, stop-info delegation, siginfo retrieval, and per-thread binary-load metadata.

## Important APIs/data structures
- `ThreadGDBRemote` derives from `Thread` and stores thread name, dispatch queue fields, queue kind/serial, libdispatch association, per-thread dynamic register info, added binaries, and detailed binary metadata.
- Constructor clones or shares `GDBRemoteDynamicRegisterInfo` depending on whether register info is reconfigurable.
- `WillResume` pushes the thread id into the owning process's `m_continue_c_tids`, `m_continue_C_tids`, `m_continue_s_tids`, or `m_continue_S_tids` vectors based on resume state and signal validity.
- `CreateRegisterContextForFrame` creates a `GDBRemoteRegisterContext` for frame zero and delegates nonzero frames to the unwinder.
- `FetchThreadExtendedInfo`, `CalculateStopInfo`, and `GetSiginfo` call back into `ProcessGDBRemote` and `GDBRemoteCommunicationClient`.

## Control flow
Thread construction binds the thread to process-level register metadata. When LLDB resumes, each thread's `WillResume` contributes its desired action to the process continue packet. After stops, `RefreshStateAfterStop` invalidates registers lazily so expedited stop-reply registers can remain useful. Queue getters first trust cached stop-reply data, then query `SystemRuntime` using the thread dispatch queue address. Register reads go through frame-zero gdb-remote contexts or unwinder-created contexts.

## Dependencies
Depends on `ProcessGDBRemote`, `ProcessGDBRemoteLog`, `GDBRemoteRegisterContext`, LLDB `Thread`, `Process`, `SystemRuntime`, `UnixSignals`, `StopInfo`, `Unwind`, `DataExtractor`, and `StringExtractorGDBRemote` utilities.

## Integration points
`ProcessGDBRemote` is a friend and uses this class for remote thread list entries and stop-info calculation. Queue metadata integrates with libdispatch/system-runtime support. Siginfo support uses `qXfer:siginfo:read` through `m_gdb_comm`. Newly added binary metadata feeds higher-level module-loading behavior.

## Risks
The static casts to `ProcessGDBRemote` assume the thread is never attached to a different process type. Queue data may be stale unless correctly cleared or refreshed. Register-context behavior depends on remote `p` packet support and the `use-g-packet-for-reading` setting. `GetSiginfo` must report unsupported packet cases cleanly.

## Test/build signals
Built with the gdb-remote plugin. Behavioral signals include remote thread-list tests, per-thread resume/step/signal tests, register read/write tests with and without `p` packet support, libdispatch queue tests, stop-reply expedited-register tests, and `qXfer:siginfo:read` tests.
