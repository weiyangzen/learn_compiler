# Research: sources/llvm-project/lldb/source/Plugins/Trace/common/ThreadPostMortemTrace.h

## Purpose
Declares `ThreadPostMortemTrace`, an LLDB `Thread` implementation for threads obtained from trace session files. It models trace data similarly to core-file thread state.

## Important APIs/data structures
- Constructor accepts owning `Process`, thread id, and optional trace `FileSpec`.
- Overrides `RefreshStateAfterStop`, `GetRegisterContext`, `CreateRegisterContextForFrame`, and `CalculateStopInfo`.
- `GetTraceFile()`: exposes the optional source trace file.
- Members: `m_thread_reg_ctx_sp` and `m_trace_file`.

## Control flow
The class delegates normal thread behavior to `Thread` but overrides register-context creation and stop handling for post-mortem trace semantics. Trace file metadata is immutable after construction.

## Dependencies
Depends on `lldb/Target/Thread.h`, `FileSpec` through the included LLDB headers, and `std::optional`.

## Integration points
Available to concrete trace plugins that need synthetic threads for trace sessions. It is built in `lldbPluginTraceCommon`, which Intel PT links against.

## Risks
The class does not encode architecture-specific register reconstruction, so register state quality depends on the implementation returning history contexts. Any future richer cursor-aware register behavior must preserve the `Thread` override contract.

## Test/build signals
Header is validated by `ThreadPostMortemTrace.cpp` and plugin consumers. Trace session import tests should observe correct thread ids, optional trace file retention, and stable register context creation.
