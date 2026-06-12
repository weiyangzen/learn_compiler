# Research: sources/llvm-project/clang-tools-extra/clangd/support/Trace.cpp

## Purpose

Implements clangd tracing sessions, JSON span/event output, CSV metric output, and tracing convenience APIs.

## Important APIs and Data Structures

`JSONTracer`, `JSONSpan`, `CSVMetricTracer`, `createJSONTracer()`, `createCSVMetricTracer()`, `trace::Session`, `trace::Span`, `Metric::record()`, and `trace::log()` are central.

## Control Flow

A session installs an event tracer in context/global state. Spans begin by deriving context, emit JSON begin/end/flow/thread metadata, and finish on destruction. Metrics record timestamped CSV rows, and instant/log events are emitted through the active tracer.

## Dependencies

Depends on clangd `Context`, LLVM JSON, chrono, formatting, threading names, dense sets, mutexes, atomics, and raw streams.

## Integration Points

Integrated with logging, performance instrumentation, memory metrics, and request-level diagnostics.

## Risks

Tracing relies on context propagation; missing propagation loses nesting. JSON/CSV output is serialized by mutexes but can still be high overhead if overused.

## Test and Build Signals

Signals are trace unit tests and manual trace files that validate span nesting, thread metadata, metric rows, and disabled tracing behavior.
