# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/DecodedThread.cpp

## Purpose
Implements the decoded Intel PT thread data container. It stores a linear stream of trace items, records sparse timing/cpu/sync metadata, tracks statistics, and exposes accessors used by trace cursors and reporting commands.

## Important APIs/data structures
- `IntelPTError`: wraps negative libipt error codes and optional instruction address.
- `DecodedThread::TraceItemStorage`: variant of error string, trace event, or instruction load address.
- `TSCRange` and `NanosecondsRange`: sparse timing ranges with range membership and interpolation logic.
- Append/notify methods: `AppendInstruction`, `AppendEvent`, `AppendError`, `AppendCustomError`, `NotifyTsc`, `NotifyCPU`, `NotifySyncPoint`.
- Stats structs: `EventsStats` and `ErrorStats`.

## Control flow
Decode code appends items through `CreateNewTraceItem`, which grows active timing ranges when present. Timing notifications create new sparse ranges only when values change and emit trace events. Accessors interpret the variant storage based on item index, while cursor code caches range lookups using `GetTSCRangeByIndex` and `GetNanosecondsRangeByIndex`.

## Dependencies
Depends on libipt (`intel-pt.h`, `pt_errstr`, `pt_errcode`), LLDB trace item/event enums, `TraceCursorIntelPT`, LLVM error utilities, and optional timing conversion data from Linux perf packets.

## Integration points
`LibiptDecoder` appends decoded instructions/events/errors into this object. `ThreadDecoder` caches it. `TraceCursorIntelPT` reads it to implement cursor navigation, ids, event/error/instruction access, CPU id, hardware clock, and wall-clock timestamps.

## Risks
Many accessors assume callers pass an item index of the correct kind; using `std::get` with a mismatched kind will assert/terminate. Wall-clock interpolation is approximate and depends on TSC conversion quality. `CalculateApproximateMemoryUsage` must be updated when members change, as the header notes.

## Test/build signals
Decoder and cursor tests should cover mixed item streams, TSC range creation, CPU changes, sync point metadata, event/error statistics, and interpolation behavior. Build requires libipt declarations and LLDB trace enums.
