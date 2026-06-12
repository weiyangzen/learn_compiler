# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtilPosix.cpp

## Purpose
Implements POSIX utility behavior shared by supported POSIX platforms: signal handlers, timers, process pipes, RSS measurement, sleeping, memory search, disassembly/search commands, and page size.

## Important APIs and Data Structures
Defines handlers for alarm, crash, interrupt, graceful exit, and file-size exceed. Exports `ExecuteCommand` with captured output, `SetSignalHandler`, `SleepSeconds`, `GetPid`, `GetPeakRSSMb`, `OpenProcessPipe`, `CloseProcessPipe`, `SearchMemory`, `DisassembleCmd`, `SearchRegexCmd`, and `PageSize`.

## Control Flow
`SetSignalHandler` installs selected handlers based on `FuzzingOptions`; `SetTimer` configures `ITIMER_REAL` at roughly half timeout plus one second. `SetSigaction` preserves existing non-default handlers, with special upstream chaining for SIGSEGV.

## Dependencies
Compiled for `LIBFUZZER_POSIX`. Depends on listed `FuzzerInternal.h`, `FuzzerTracePC.h`, and POSIX signal/resource/process APIs.

## Integration Points
Signal handlers invoke `Fuzzer` static callbacks. `SearchMemory` feeds mutation compare helpers. Command output capture supports symbol/dataflow and merge tooling.

## Risks
Async signal behavior is delicate, especially with sanitizer handlers. Existing handlers are not replaced except for SIGSEGV chaining, so embedding contexts can affect libFuzzer's crash handling. `memmem` availability is assumed on these targets.

## Test and Build Signals
Timeout, interrupt, crash, SIGXFSZ, graceful-exit, RSS reporting, and command-output tests should cover this implementation.
