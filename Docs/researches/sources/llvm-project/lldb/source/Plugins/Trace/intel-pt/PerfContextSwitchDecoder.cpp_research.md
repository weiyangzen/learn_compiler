# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/PerfContextSwitchDecoder.cpp

## Purpose
Implements decoding of Linux `perf_event_open` context-switch traces for Intel PT system-wide tracing. It reconstructs intervals during which a thread continuously ran on a CPU and filters context-switch data by process id.

## Important APIs/data structures
- Local perf record definitions copied from Linux UAPI: `perf_event_header` and `PerfContextSwitchRecord`.
- `ContextSwitchRecord`: normalized record using TSC rather than nanoseconds.
- `ThreadContinuousExecution` constructors/accessors for complete, hinted, and one-sided execution intervals.
- `RecoverExecutionsFromConsecutiveRecords`: converts adjacent switch records into execution intervals.
- Public functions `DecodePerfContextSwitchTrace` and `FilterProcessesFromContextSwitchTrace`.

## Control flow
Decoding iterates record-by-record using each header's `size`, sanity-checks type/size, converts context-switch timestamps from nanoseconds to TSC, and compares each record with the previous one. Consecutive in/out combinations produce complete intervals or hinted intervals when switch-in/out records are missing. At EOF, a trailing switch-in becomes an `OnlyStart` interval. Filtering copies only context-switch records for selected pids plus perf error records.

## Dependencies
Depends on `LinuxPerfZeroTscConversion`, LLDB pid/tid/cpu types, LLVM `Expected`/`Error`, and standard optional/set/vector support. It intentionally avoids including platform `perf_event.h` for non-Linux builds.

## Integration points
`LibiptDecoder` uses `ThreadContinuousExecution` intervals to associate per-CPU Intel PT PSB blocks with a specific thread and to report gaps in trace data. Process filtering supports reducing context-switch trace data to target processes.

## Risks
The decoder uses `reinterpret_cast` into raw byte buffers and assumes enough bytes exist for the declared record type after the header sanity check. Sanity checks catch extreme sizes/types but not every malformed short record shape. Hinted intervals are approximations and can affect trace attribution around missing records.

## Test/build signals
Tests should cover all consecutive switch combinations, malformed sizes/types, non-monotonic timestamps, final incomplete intervals, filtering behavior, and preservation of perf error records. Build is platform-independent because UAPI constants are copied locally.
