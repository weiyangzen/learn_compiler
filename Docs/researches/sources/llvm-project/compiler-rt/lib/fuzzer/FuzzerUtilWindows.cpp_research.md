# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtilWindows.cpp

## Purpose
Implements Windows-specific libFuzzer utilities for exception/signal handling, timers, process execution, memory search, output discard, RSS/PID reporting, disassembly command selection, page size, and thread naming.

## Important APIs and Data Structures
Key APIs are `SetSignalHandler`, `SleepSeconds`, `GetPid`, `GetPeakRSSMb`, process pipe and command execution helpers, `SearchMemory`, `DisassembleCmd`, `SearchRegexCmd`, `DiscardOutput`, `PageSize`, and `SetThreadName`. Internal `TimerQ` wraps Windows timer queues.

## Control Flow
`SetSignalHandler` stores options globally, installs timer callbacks for alarms, console control handlers for interrupts, unhandled exception filter for crash classes, and SIGABRT handler when requested. Exception codes are mapped to libFuzzer crash categories before delegating to static callbacks.

## Dependencies
Compiled only for `LIBFUZZER_WINDOWS`. Depends on Win32 APIs, PSAPI memory counters, CRT `_popen` and `_pclose`, and listed command/IO/internal headers.

## Integration Points
Backs the platform-neutral `FuzzerUtil.h` contract on Windows. Merge and fork use command execution; timeout/crash paths call into `FuzzerLoop.cpp`.

## Risks
Unhandled exception filters can conflict with host process filters. `SearchMemory` is a simple O(n*m) implementation. `DisassembleCmd` exits if `dumpbin` is unavailable.

## Test and Build Signals
Windows compiler-rt builds, timeout and crash tests, dumpbin discovery tests, output-discard tests, and thread-name smoke tests validate this file.
