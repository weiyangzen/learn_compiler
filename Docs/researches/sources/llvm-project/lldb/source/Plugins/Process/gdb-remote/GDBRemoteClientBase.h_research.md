# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteClientBase.h

## Purpose

`GDBRemoteClientBase.h` declares the shared client base for gdb-remote packet clients. It combines `GDBRemoteCommunication` transport with LLDB `Broadcaster` events and defines the synchronization contract that lets one continue thread and multiple async packet senders safely share a single remote protocol connection.

## Important APIs/data structures

- `GDBRemoteClientBase : GDBRemoteCommunication, Broadcaster`: transport plus event source for client-side gdb-remote sessions.
- `eBroadcastBitRunPacketSent`: event bit emitted when a run packet is sent.
- `ContinueDelegate`: callback interface for async stdout, async misc packets, stop replies, and JSON structured-data packets observed while running.
- `SendContinuePacketAndWaitForResponse`: run-loop entry point returning an LLDB `StateType`.
- `SendPacketAndWaitForResponse`, `ReadPacketWithOutputSupport`, `SendPacketAndReceiveResponseWithOutputSupport`, and `SendPacketAndExpectResponse`: synchronized request helpers.
- `Lock`: RAII async-sender lock that can avoid interrupting, interrupt-and-wait, or report failure to acquire.
- Private state: `m_continue_packet`, `m_interrupt_endpoint`, `m_async_count`, `m_is_running`, and `m_should_stop` encode the continue/async ownership state.
- `ContinueLock`: private RAII lock used only by the continue thread.

## Control flow

The header documents the ownership state machine. With no continue packet and zero async senders, the connection is free. With a continue packet and no async senders, the continue thread owns the connection. If async senders appear while the continue thread owns it, they interrupt and wait. Once `m_is_running` is false with async senders present, async senders use `m_async_mutex`; the continue thread waits for `m_async_count` to return to zero before resuming.

Public packet helpers are layered over this state machine. Async callers use `Lock`; the continue loop uses `ContinueLock`; no-lock helpers are protected methods for callers that already own the sequence.

## Dependencies

The declarations depend on `GDBRemoteCommunication.h`, LLDB `Broadcaster`, LLVM `StringRef` and function references, C++ chrono, mutex, condition variable, and integer headers. `UnixSignals` and `StringExtractorGDBRemote` are used in method signatures through included communication and LLDB utility headers.

## Integration points

Derived classes, especially `GDBRemoteCommunicationClient`, inherit the packet transport and override `OnRunPacketSent` to update client-specific state. Higher-level process code implements `ContinueDelegate` so process events can be updated while the base class owns the wire protocol loop. Callers that need thread-specific multi-packet sequences can use the no-lock protected helper after acquiring `Lock`.

## Risks

The API exposes both locked and no-lock send paths, so derived classes must not call no-lock methods without holding the correct ownership. The recursive async mutex serializes async callers but does not by itself coordinate with the continue thread; that coordination must go through `Lock`. A zero interrupt timeout has special semantics: it refuses to interrupt a running target and can fail to acquire, so call sites must handle `operator bool()` carefully.

## Test/build signals

Compilation catches interface mismatches with the `.cpp` implementation and derived client. Tests should assert the documented state transitions by driving continue, async no-interrupt sends, async interrupt sends, and cancellation. Event tests should verify `eBroadcastBitRunPacketSent` is emitted only through the run-packet hook and that derived overrides can call the base hook without losing the event.
