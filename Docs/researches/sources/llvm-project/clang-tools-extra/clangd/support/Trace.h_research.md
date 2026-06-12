# Research: sources/llvm-project/clang-tools-extra/clangd/support/Trace.h

## Purpose

Declares clangd's tracing and metric instrumentation API.

## Important APIs and Data Structures

Important types are `trace::Metric`, `EventTracer`, `Session`, `Span`, plus factories `createJSONTracer()` and `createCSVMetricTracer()`, and helpers `log()`/`enabled()`.

## Control Flow

Callers create a `Session`, wrap work in `Span`, attach details through JSON objects, and record metric values with optional labels.

## Dependencies

Depends on clangd `Context`, LLVM string/twine/json/raw-stream support, chrono, strings, and vectors.

## Integration Points

Used by support utilities, request handling, background indexing, and memory reporting.

## Risks

Instrumentation should avoid expensive detail construction when tracing is disabled; metric label cardinality must remain controlled.

## Test and Build Signals

Signals are compile coverage and tests for tracing enabled/disabled behavior, span RAII, and metric output.
