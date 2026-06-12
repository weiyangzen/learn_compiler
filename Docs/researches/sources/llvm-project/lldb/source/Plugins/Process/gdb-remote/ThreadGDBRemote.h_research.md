# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/ThreadGDBRemote.h

## Purpose
Declares the gdb-remote `Thread` implementation used by `ProcessGDBRemote` for remote protocol threads.

## Important APIs/data structures
- Public thread overrides include `WillResume`, `RefreshStateAfterStop`, `GetName`, queue accessors, `GetRegisterContext`, `CreateRegisterContextForFrame`, `FetchThreadExtendedInfo`, and binary metadata fetchers.
- Queue state fields include `m_dispatch_queue_name`, `m_thread_dispatch_qaddr`, `m_dispatch_queue_t`, `m_queue_kind`, `m_queue_serial_number`, and `m_associated_with_libdispatch_queue`.
- Register state is represented by `m_reg_info_sp` and the inherited `m_reg_context_sp`.
- Protected helpers include `PrivateSetRegisterValue`, `SetStopInfoFromPacket`, `CalculateStopInfo`, and `GetSiginfo`.

## Control flow
The class exposes thread-local state to LLDB and delegates process-sensitive work to `ProcessGDBRemote`. The register context is created lazily, queue information can be cached from stop replies or fetched from runtime services, and stop info is calculated through the owning process.

## Dependencies
Depends on LLDB `Thread`, `StructuredData`, and `GDBRemoteRegisterContext`. It forward-declares `ProcessGDBRemote` and `StringExtractor`, and grants `ProcessGDBRemote` friendship for stop-packet and register setup.

## Integration points
Instances are created by `ProcessGDBRemote::CreateThread` and inserted into LLDB's thread list. The class is the per-thread endpoint for gdb-remote register access, resume packet construction, queue presentation, extended info, siginfo, and newly added binary notifications.

## Risks
Because process internals are accessed through friendship and static casts, ownership assumptions are tight. The header exposes mutable state fields to friend code, so invariants around cached queue data, register info cloning, and added-binary metadata must be preserved across stop/resume transitions.

## Test/build signals
Compilation validates declarations against the implementation and `ProcessGDBRemote`. Runtime coverage should include thread creation, queue metadata, register-context creation for frame zero and unwound frames, stop-info calculation, and extended thread info retrieval.
