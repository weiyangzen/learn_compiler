# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/StackTraceRequestHandler.cpp

## Purpose
This handler implements DAP `stackTrace`, converting LLDB frames, optional extended backtraces, and frame-format options into protocol `StackFrame` objects with paging metadata.

## Important APIs/Data Structures
- `StackTraceRequestHandler::Run` returns `StackTraceResponseBody`.
- `CreateStackFrame` maps `lldb::SBFrame` to protocol `StackFrame`.
- `CreateExtendedStackFrameLabel` creates label frames between normal and extended backtrace stacks.
- `FillStackFrames` recursively flattens a thread's stack plus extended backtraces.
- `MakeDAPFrameID`, `dap.ResolveSource`, and `IsAssemblySource` connect LLDB frames to DAP frame IDs and sources.

## Control Flow
The request first requires a stopped process and a valid thread. It chooses the configured frame format, then optionally builds a new `SBFormat` from requested stack-frame formatting fields. `FillStackFrames` walks frames from `startFrame` until `levels` are filled, inserts label frames for extended backtraces, and breadth-first traverses available extended backtrace types when enabled. The response reports the collected frames and estimates `totalFrames`, adding a page-size hint when more frames may exist.

## Dependencies
The file depends on `DAP.h`, `DAPError.h`, `LLDBUtils.h`, protocol requests/types, `ProtocolUtils.h`, and LLDB frame/thread/process/format APIs.

## Integration Points
Returned frame IDs are consumed by later `scopes`, `variables`, `evaluate`, and `stepInTargets` requests. Source resolution integrates with source/disassembly handling: normal sources receive line/column data, while assembly sources use symbol-relative instruction positions.

## Risks
Extended backtrace flattening depends on offset accounting with synthetic label positions, which is easy to regress around paging boundaries. Custom format construction only partially supports requested DAP fields and can fail through `SBFormat`. Assembly line calculation reads instructions from symbol start to PC, which may be expensive or unavailable.

## Test/Build Signals
Important tests include stopped-state enforcement, invalid thread handling, default and custom frame formats, artificial/hidden frames, assembly frames, pagination, and extended backtrace display. Build signals include correct linkage to LLDB `SBFormat` and protocol `StackFrame` serialization.
