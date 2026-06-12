# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_report_fuchsia.cpp

## Purpose
Provides Fuchsia-specific stubs for fatal signal report functions in symbolizer-markup builds. The implementation intentionally does no local deadly-signal formatting in these hooks.

## Important APIs and Data Structures
Defines `StartReportDeadlySignal`, `ReportDeadlySignal`, and `HandleDeadlySignal` under `SANITIZER_SYMBOLIZER_MARKUP`. The signatures preserve the common interfaces using `SignalContext`, thread id, unwind callback, and unwind context parameters.

## Control Flow
All three functions return immediately. No lock is taken, no stack is unwound, no signal context is printed, and `HandleDeadlySignal` does not call `Die` in this stub.

## Dependencies
The file depends only on `sanitizer_platform.h` and `sanitizer_common.h` when `SANITIZER_SYMBOLIZER_MARKUP` is active. Types come from the common sanitizer declarations.

## Integration Points
This file supplies the Fuchsia-specific definitions that replace the generic fatal-signal reporting implementation excluded for Fuchsia in `sanitizer_symbolizer_report.cpp`. It keeps link compatibility for code that calls the common report functions.

## Risks
The empty behavior means diagnostics and termination must be handled elsewhere in the Fuchsia sanitizer/runtime environment. If other code assumes `HandleDeadlySignal` always aborts, this platform override would be surprising. Any future Fuchsia signal-reporting work must coordinate with markup logging expectations.

## Test and Build Signals
Build signal is successful Fuchsia symbolizer-markup linking without duplicate generic definitions. Runtime signals should be checked in Fuchsia-specific tests to ensure fatal signal handling is provided by the expected platform layer and sanitizer stubs do not suppress required process termination.
