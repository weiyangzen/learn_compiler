# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerLLGS.h

## Purpose

`GDBRemoteCommunicationServerLLGS.h` declares the low-level LLDB gdb-remote server used by `lldb-server`/LLGS to launch, attach, control, and observe native debuggee processes through the GDB remote protocol. The class combines packet handling from `GDBRemoteCommunicationServerCommon` with `NativeProcessProtocol::NativeDelegate` callbacks so process state changes can be translated into stop replies, notifications, register/memory responses, breakpoint operations, tracing packets, and non-stop-mode behavior.

## Important APIs and Data Structures

The central type is `GDBRemoteCommunicationServerLLGS`, derived from `GDBRemoteCommunicationServerCommon` and `NativeProcessProtocol::NativeDelegate`. Public entry points include `SetLaunchInfo`, `LaunchProcess`, `AttachToProcess`, `AttachWaitProcess`, `InitializeConnection`, `SendStructuredDataPacket`, and delegate callbacks such as `InitializeDelegate`, `ProcessStateChanged`, `DidExec`, and `NewSubprocess`.

`DebuggedProcess` owns a `std::unique_ptr<NativeProcessProtocol>` plus per-process flags such as `vkilled`. Active debuggees are tracked in `m_debugged_processes` by pid, protected by `m_debugged_process_mutex`. Current and continue context are split across `m_current_tid`, `m_continue_tid`, `m_current_process`, and `m_continue_process`.

Protocol state is represented by fields such as `m_thread_suffix_supported`, `m_list_threads_in_stop_reply`, `m_non_stop`, `m_disabling_non_stop`, `m_extensions_supported`, queued stop/stdio notifications, saved register buffers, and an xfer object buffer map. `m_reg_bytes` is a reusable register-sized scratch buffer sized by `RegisterValue::kMaxRegisterByteSize`.

## Control flow

The server is constructed with a `MainLoop` and a native process manager, then receives a connection through `InitializeConnection`. `LaunchProcess`, `AttachToProcess`, and `AttachWaitProcess` create or bind a `NativeProcessProtocol`, after which the delegate callbacks drive state transitions. When a native process stops, exits, execs, or creates a subprocess, this class prepares and emits GDB remote protocol responses.

Packet handling is declared as many `Handle_*` methods. The covered packet surface includes process lifecycle packets (`k`, `vKill`, `vAttach`, `vAttachWait`, `vRun`, `D`), thread selection and enumeration (`H`, `qC`, `qfThreadInfo`, `qsThreadInfo`, `jThreadsInfo`, suffix parsing), execution control (`c`, `C`, `s`, `vCont`, `vCtrlC`, `QNonStop`, `vStopped`), register and memory access (`g`, `p`, `P`, `QSaveRegisterState`, `QRestoreRegisterState`, `m`, `x`, `M`, memory regions, memory tags), breakpoints/watchpoints (`Z`, `z`, `jMultiBreakpoint`), trace packets (`jLLDBTrace*`), file/module queries, core saving, and structured data.

Stop responses flow through helpers such as `PrepareStopReplyPacketForThread`, `SendStopReplyPacketForThread`, `SendStopReasonForState`, and `EnqueueStopReplyPackets`. Non-stop mode adds asynchronous notification queues and acknowledgement handling.

## Dependencies

This header depends on LLDB host and process abstractions including `Communication`, `MainLoop`, `NativeProcessProtocol`, `RegisterValue`, `FileSpec`, `ArchSpec`, `Stream`, and `MemoryBuffer`. It also relies on protocol helpers from `GDBRemoteCommunicationServerCommon`, `StreamGDBRemote`, `StringExtractorGDBRemote`, LLVM containers, JSON values, mutexes, and standard unordered maps/sets.

## Integration points

The class is the server-side bridge between GDB remote packets and native process backends. It integrates with `ProcessGDBRemote` clients through packet semantics, with `NativeProcessProtocol::Manager` to launch/attach/manage native targets, with LLDB tracing extensions, with xfer XML/object generation, and with the main event loop for network and stdio forwarding.

The declared `LLGSArgToURL` helper supports command-line endpoint setup by translating LLGS arguments into connection URLs. `FindModuleFile`, `ReadXferObject`, `HandleFeatures`, and `BuildTargetXml` connect server capability negotiation and module metadata back into the rest of LLDB.

## Risks

This class has a broad protocol surface, so state bugs can appear as mismatched current thread/process selection, stale stop notifications, or incorrect behavior when multiple processes are debugged. Non-stop mode and notification queues require careful synchronization with `m_debugged_process_mutex`, packet ordering, and process callbacks. Saved register state and xfer buffers can become stale if process-specific data is not cleared at the right lifecycle boundary.

Because the file is a declaration-only view, the behavioral guarantees depend on implementation files registering every handler consistently and keeping the public/delegate methods aligned with `NativeProcessProtocol` changes.

## Test/Build Signals

Build signals include successful compilation against `NativeProcessProtocol::NativeDelegate`, `GDBRemoteCommunicationServerCommon`, and all declared packet handler signatures. Useful test signals are LLDB gdb-remote tests that launch, attach, detach, kill, single-step, continue, read/write memory and registers, exercise non-stop mode, handle fork/exec subprocess events, save/restore register state, and negotiate XML/xfer and trace features.
