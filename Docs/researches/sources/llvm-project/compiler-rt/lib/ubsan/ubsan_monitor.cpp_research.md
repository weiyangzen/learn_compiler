# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_monitor.cpp

## Purpose

`ubsan_monitor.cpp` implements monitor hooks that expose the current UBSan diagnostic to external observers.

## Important APIs and Data Structures

It defines `UndefinedBehaviorReport` construction, `RegisterUndefinedBehaviorReport()`, weak default `__ubsan_on_report()`, and `__ubsan_get_current_report_data()`.

## Control Flow

A report object registers itself while the sanitizer report lock is held, copies diagnostic text, then calls `__ubsan_on_report()`. A monitor can call `__ubsan_get_current_report_data()` to retrieve issue kind, message, source coordinates or unknown location, and memory address if applicable.

## Dependencies

It depends on `ubsan_monitor.h`, `ubsan_diag.h` location types, sanitizer weak-default macros, and `InternalScopedString`.

## Integration Points

Diagnostics create `UndefinedBehaviorReport` so embedders, debuggers, or platform monitor code can observe reports without parsing stderr.

## Risks

`CurrentUBR` is a single global valid only until the next report. The accessor assumes non-null output pointers and mutates the first message character to uppercase. Callers must copy returned data if they need to preserve it.

## Test and Build Signals

Runtime signals include overridden `__ubsan_on_report()` callbacks firing, monitor data matching emitted diagnostics, unknown locations reported safely, and no races while the report lock is held.
