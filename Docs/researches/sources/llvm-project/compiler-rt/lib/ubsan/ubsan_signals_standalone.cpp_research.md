# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_signals_standalone.cpp

## Purpose

`ubsan_signals_standalone.cpp` installs standalone UBSan deadly-signal handling and stack capture support.

## Important APIs and Data Structures

It defines `InitializeDeadlySignals()`, `ubsan_GetStackTrace()`, internal `OnStackUnwind()`, and `UBsanOnDeadlySignal()` where signal handling is supported, plus a no-op initializer for unsupported builds.

## Control Flow

Initialization registers sanitizer-common signal handlers once. On a deadly signal, the handler captures a stack trace from the signal context and delegates to `HandleDeadlySignal()` with UBSan's unwind callback.

## Dependencies

It depends on `ubsan_platform.h`, `ubsan_signals_standalone.h`, sanitizer common signal handling, stacktrace APIs, and platform signal support macros.

## Integration Points

Standalone initialization calls this so UBSan can report crashes consistently with sanitizer-common formatting.

## Risks

Signal handling is platform-sensitive and must not be installed twice. Stack unwinding from a signal context can be incomplete or unsafe on some targets, so guarded no-op behavior matters.

## Test and Build Signals

Build signals are real or stub compilation by platform. Runtime signals include deadly-signal reports with stacks in standalone UBSan and no duplicate handler installation.
