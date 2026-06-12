# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerLLGS.cpp

## Purpose

`GDBRemoteCommunicationServerLLGS.cpp` implements the LLGS concrete GDB remote server: the server-side packet engine that controls native debugged processes through `NativeProcessProtocol` and `NativeThreadProtocol`. It extends the common server with process launch/attach, run control, stop replies, register and memory access, breakpoints/watchpoints, qXfer objects, tracing, memory tags, non-stop notifications, save-core support, and connection/stdio forwarding.

This file is the main bridge between the wire protocol and LLDB's native process abstraction. Most handlers parse a GDB remote packet, validate current process/thread state, call a native process or thread method, and serialize the result back into protocol form.

## Important APIs and Data Structures

- `GDBRemoteCommunicationServerLLGS(MainLoop &, NativeProcessProtocol::Manager &)` stores the main loop and process manager, then registers LLGS-specific packet handlers.
- `RegisterPacketHandlers()` binds a broad packet surface: continue/step, thread selection, memory/register read/write, breakpoints, attach/run/detach/kill, qXfer, trace JSON packets, memory tags, non-stop mode, stdio/stop notification ACKs, and save-core.
- `m_process_manager` launches and attaches native processes.
- `m_debugged_processes` owns debugged `NativeProcessProtocol` instances, keyed by pid, with flags such as `vkilled`.
- `m_current_process` and `m_continue_process` track protocol-selected process contexts for general and run-control operations.
- `m_current_tid` and `m_continue_tid` track selected threads for general and run-control operations.
- Stop-notification state includes `m_non_stop`, `m_disabling_non_stop`, `m_stop_notification_queue`, and `m_stdio_notification_queue`.
- Register save/restore uses `m_saved_registers_map`, `m_saved_registers_mutex`, and monotonically increasing save IDs.
- qXfer chunking uses `m_xfer_buffer_map`, caching generated `MemoryBuffer` objects until transfer completion.
- Helper result types for breakpoints are modeled with `BreakpointOK`, `BreakpointError`, `BreakpointIllFormed`, and `BreakpointResult`, with local variants for breakpoint vs watchpoint behavior.

## Control flow

Startup registers every LLGS packet handler after the common server constructor has already registered common handlers. Launch flow starts from common launch state or `vRun`. `LaunchProcess()` checks arguments, configures separate process group and debug flags, sets up PTY redirection when stdio should flow through the remote protocol, calls `m_process_manager.Launch`, records the process in `m_debugged_processes`, enables negotiated extensions, and starts stdout/stderr forwarding through `$O` packets when applicable.

Attach flow is handled by `AttachToProcess`, `AttachWaitProcess`, `Handle_vAttach`, `Handle_vAttachWait`, and `Handle_vAttachOrWait`. It prevents attaching while another process is already debugged in single-process mode, polls process lists for name-based attach-wait, attaches through the process manager, sets current/continue process pointers, enables extensions, and sends an initial stop reply.

The main-loop integration is through `InitializeConnection` and `DataAvailableCallback`. The callback repeatedly calls `GetPacketAndSendResponse` with zero timeout until no packet is pending, and terminates the main loop on non-timeout packet-processing failure.

State changes arrive through the native-process delegate methods. `ProcessStateChanged` drains process output before stop/exit notifications, stops stdio forwarding in all-stop mode, then calls `HandleInferiorState_Stopped` or `HandleInferiorState_Exited`. Stop replies are built by `PrepareStopReplyPacketForThread`, which serializes signal, thread id, optional thread list, JSON stop info, per-thread PCs, expedited registers, reason strings, exception details, fork/vfork child identifiers, and library-event flags. In non-stop mode, replies are queued and acknowledged through `vStopped`.

Run control is implemented through `Handle_c`, `Handle_C`, `Handle_s`, and `Handle_vCont`. The code constructs `ResumeActionList` objects, supports continue, signal-continue, step, signal-step, and stop-all (`t`) actions, validates process/thread IDs including multiprocess syntax, and calls `ResumeProcess` or `Interrupt` as appropriate. In all-stop mode continue-style commands do not send immediate OK; the later stop or exit packet is the response. In non-stop mode `SendContinueSuccessResponse` sends OK.

Thread and register handlers select threads through `H`, thread suffixes, or current-thread fallback. `qRegisterInfo` serializes register metadata, `g` reads all non-contained registers into a register buffer, `p` reads one register, `P` writes one register, and `QSaveRegisterState`/`QRestoreRegisterState` store complete register snapshots.

Memory handlers include `m` and `x` reads, `M` writes, `_M` allocation, `_m` deallocation, memory-region info, and memory tags (`qMemTags`, `QMemTags`). Breakpoint handlers parse `Z`/`z` packets into software/hardware breakpoint or watchpoint operations and can batch requests through `jMultiBreakpoint`.

qXfer reads build or cache objects for `auxv`, `siginfo`, `libraries-svr4`, `libraries`, and `features:target.xml`. The target XML is generated from the first thread's register context. Trace handlers parse JSON requests and call native process trace APIs. qSupported appends LLGS-specific features and gates multiprocess/fork/vfork support through both client feature strings and process-manager-supported extensions.

## Dependencies

- The class depends on `GDBRemoteCommunicationServerLLGS.h`, `GDBRemoteCommunicationServerCommon`, and the base transport/packet response helpers.
- Native debugging depends heavily on `NativeProcessProtocol`, `NativeProcessProtocol::Manager`, `NativeThreadProtocol`, `NativeRegisterContext`, `ResumeActionList`, `RegisterInfo`, and `RegisterValue`.
- Host dependencies include `MainLoop`, `ConnectionFileDescriptor`, `FileSystem`, `Host`, `HostInfo`, `Socket`, `FileAction`, and process launch structures.
- Packet parsing and formatting use `StringExtractorGDBRemote`, `StreamGDBRemote`, `StreamString`, LLDB `Status`, `State`, `MemoryRegionInfo`, and GDB remote utility structures.
- LLVM support includes JSON parsing/printing, `Expected`, `Error`, `MemoryBuffer`, string utilities, URI parsing, and target triples.

## Integration points

- The common server calls LLGS's `LaunchProcess()` after parsing `A` packets, and LLGS also handles `vRun` directly.
- `NativeProcessProtocol` is the core integration point for process operations: launch, attach, kill, detach, resume, interrupt, memory, registers via threads, breakpoints/watchpoints, auxv, loaded libraries, trace, memory tags, save-core, and extension enablement.
- `NativeThreadProtocol` provides stop reasons, names, register contexts, siginfo, and per-thread register operations.
- `ProcessGDBRemote` clients consume the stop replies, qSupported features, register info, memory-region info, qXfer objects, JSON thread info, trace replies, and memory tag packets emitted here.
- The LLGS URL helper `LLGSArgToURL` integrates command-line connection arguments with `ConnectionFileDescriptor` URL schemes.

## Risks

- The file manages several related protocol modes: all-stop, non-stop, multiprocess, fork/vfork, thread suffixes, and list-threads-in-stop-reply. Bugs often arise when state from one mode leaks into another.
- `m_current_process` and `m_continue_process` can diverge. Handlers must use the correct one for general operations versus run-control operations.
- Non-stop notification queues rely on client ACK packets (`vStopped`, `vStdio`). Incorrect queue management can lose stop notifications or prevent server termination after exit.
- Many handlers validate process existence with similar but not identical error codes. Refactors should preserve client-visible behavior where tests depend on exact packet replies.
- Packet parsing for memory tags, vCont, qXfer, breakpoints, and thread IDs is strict. Accepting malformed input can misroute operations; rejecting legacy-but-valid input can break remote clients.
- qXfer buffers are cached by object/action/annex and cleared on transfer completion or exec. Missing cleanup can return stale target XML or library data after exec.
- Register serialization depends on target byte order, register offsets, contained registers, and dynamic offsets. Misinterpreting these can corrupt `g`/`p`/`P` behavior.
- `AttachWaitProcess` polls indefinitely until a match or ambiguity. Callers need cancellation/connection shutdown behavior from the surrounding main loop.

## Test/Build Signals

- LLGS packet tests should cover launch, attach, attach-wait, detach, kill, `vRun`, all-stop continue/step, non-stop `QNonStop`, `vCont` combinations, thread selection, and multiprocess thread IDs.
- Register tests should cover `qRegisterInfo`, `g`, `p`, `P`, save/restore register state, target XML, contained registers, and dynamic register offsets.
- Memory tests should cover `m`, `x`, `M`, `_M`, `_m`, memory-region info, memory-tag read/write, partial reads, invalid addresses, zero lengths, and malformed packets.
- Breakpoint/watchpoint tests should cover all `Z`/`z` stoppoint types, invalid packet forms, unsupported hardware cases, and `jMultiBreakpoint` result ordering.
- qXfer tests should cover auxv, siginfo, libraries, libraries-svr4, features target XML, chunking with `m`/`l` prefixes, and buffer cleanup after final chunk or exec.
- Trace and save-core tests should verify JSON parsing errors, unsupported native process errors, successful binary trace data escaping, and core-path replies.
- Build signals are strong around changes to `NativeProcessProtocol`, `NativeThreadProtocol`, `NativeRegisterContext`, `RegisterInfo`, `MemoryRegionInfo`, and `StringExtractorGDBRemote` packet enums.
