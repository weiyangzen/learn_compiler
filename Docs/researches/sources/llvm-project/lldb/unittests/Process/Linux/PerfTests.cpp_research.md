# Research: sources/llvm-project/lldb/unittests/Process/Linux/PerfTests.cpp

## Purpose
This x86_64-only test validates conversion from TSC values to nanoseconds using Linux perf conversion parameters.

## Important APIs and Data Structures
The file uses `LoadPerfTscConversionParameters`, `LinuxPerfZeroTscConversion::ToNanos`, LLVM `Expected`, and a local `readTsc` helper using `cpuid` and `rdtscp`.

## Control Flow
The test loads perf conversion parameters, skips if unavailable, reads TSC before and after a one-second sleep, skips if `rdtscp` is unsupported, converts both readings to nanoseconds, and asserts the delta is at least one second but less than one second plus 500 microseconds.

## Dependencies
Dependencies are Linux perf support, inline x86_64 assembly, LLVM error utilities, GoogleTest, and system sleep behavior.

## Integration Points
The test checks the Linux process plugin's perf timing conversion path against real hardware timing.

## Risks
It is hardware and environment sensitive. The 500 microsecond overhead allowance may be brittle under loaded systems or virtualized clocks.

## Test/Build Signals
On x86_64, passing indicates perf conversion parameters map TSC ticks to wall-time nanoseconds consistently with a real one-second sleep. Otherwise the file is excluded by preprocessor guards or skipped.
