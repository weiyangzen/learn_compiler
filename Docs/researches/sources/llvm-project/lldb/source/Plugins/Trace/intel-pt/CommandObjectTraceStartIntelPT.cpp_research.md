# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/CommandObjectTraceStartIntelPT.cpp

## Purpose
Implements LLDB command objects for starting Intel PT tracing at thread or process scope and provides user-friendly byte-size parsing for command options.

## Important APIs/data structures
- `CommandObjectThreadTraceStartIntelPT::CommandOptions`: parses per-thread trace size, TSC enablement, and PSB period.
- `CommandObjectProcessTraceStartIntelPT::CommandOptions`: parses process trace size, process buffer limit, TSC, PSB period, per-CPU tracing, and cgroup filtering.
- `DoExecuteOnThreads` and `DoExecute`: delegate to `TraceIntelPT::Start`.
- `ParsingUtils::ParseUserFriendlySizeExpression`: converts numeric strings with B/K/KB/KiB/M/MB/MiB suffixes into bytes.

## Control flow
Option parsing uses generated option tables to map short option ids to fields. Defaults are restored in `OptionParsingStarting` from `TraceIntelPTConstants`. Thread command execution receives resolved tids from `CommandObjectMultipleThreads` and calls the thread-scoped `Start`. Process command execution calls the process-scoped `Start` with process-wide options.

## Dependencies
Depends on generated `TraceIntelPTCommandOptions.inc`, `TraceIntelPT`, trace constants, LLDB command interpreter/return APIs, `OptionParser`, `Process`, `Trace`, LLVM `StringRef`, `DenseMap`, and `Status`.

## Integration points
These command objects are installed by the Intel PT trace plugin to back `thread trace start` and `process trace start` command surfaces. They are the user-facing entry point into `TraceIntelPT::Start`.

## Risks
Size parsing multiplies without overflow checks, so very large numeric inputs can wrap. All K and M suffixes are treated as binary units by design, which may surprise users expecting decimal units. Negative PSB periods are rejected, but zero is accepted if passed.

## Test/build signals
Command parser tests should cover option defaults, suffix parsing, invalid units, invalid PSB values, and correct propagation of options into mocked or real `TraceIntelPT::Start` calls. Build requires generated option include files.
