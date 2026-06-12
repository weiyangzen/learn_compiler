# Research: sources/llvm-project/lldb/source/Plugins/Trace/common/ThreadPostMortemTrace.cpp

## Purpose
Implements a minimal `Thread` subclass for threads reconstructed from trace session files rather than live execution. It provides a stable register context placeholder and exposes the optional trace file stored by the header.

## Important APIs/data structures
- `RefreshStateAfterStop()`: no-op for post-mortem trace threads.
- `GetRegisterContext()`: lazily creates and caches a register context.
- `CreateRegisterContextForFrame(StackFrame *)`: returns `RegisterContextHistory`.
- `CalculateStopInfo()`: returns false because no live stop reason is calculated here.
- `GetTraceFile()`: returns the optional `FileSpec`.

## Control flow
Register context requests go through `GetRegisterContext`; if no context exists, a history register context is created for frame zero using the process address byte size and an invalid PC. Stop refresh and stop-info calculation intentionally do not mutate state.

## Dependencies
Depends on `RegisterContextHistory`, `Process`, and `RegisterContext`. It uses standard memory/optional support and LLDB thread base APIs.

## Integration points
Used by trace plugins when representing threads from loaded trace sessions, similar to core-file threads. Intel PT code includes this common header as part of its decoding path for trace-backed threads.

## Risks
The register context is a placeholder and does not yet reflect the current cursor position in the trace. Consumers expecting precise register state from trace instructions need additional implementation beyond this file.

## Test/build signals
Built in `lldbPluginTraceCommon`. Test signals include ability to instantiate trace-backed threads, request register contexts without crashing, and preserve the trace file path for loaded post-mortem traces.
