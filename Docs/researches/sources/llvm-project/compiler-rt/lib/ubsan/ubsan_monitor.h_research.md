# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_monitor.h

## Purpose

`ubsan_monitor.h` declares the UBSan diagnostic monitor interface and report snapshot object.

## Important APIs and Data Structures

It defines `UndefinedBehaviorReport` with issue kind, `Location`, and message buffer. It declares `RegisterUndefinedBehaviorReport()`, external C `__ubsan_on_report()`, and `__ubsan_get_current_report_data()`.

## Control Flow

Diagnostic emission constructs an `UndefinedBehaviorReport`; monitor hooks are then notified and may pull details through the C interface.

## Dependencies

The header depends on `ubsan_diag.h` for `Location` and `InternalScopedString`, and `ubsan_value.h` for sanitizer interface definitions.

## Integration Points

It is included by diagnostics and monitor implementation code, and its C symbols are exported through `ubsan_interface.inc`.

## Risks

The report stores a reference to a `Location`, so lifetime is tied to report emission. The C API exposes borrowed pointers with limited lifetime.

## Test and Build Signals

Build signals are monitor implementation and export-list generation compiling. Runtime signals include monitor callbacks receiving issue kind, message, filename/line/column, and memory address for representative reports.
