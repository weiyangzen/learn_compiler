# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_trace_test.cpp

## Purpose
This file tests TSan trace part allocation, retention, recycling, and accounting across active and finished threads.

## Important APIs/data structures
It uses `Trace`, `TracePart`, `ThreadArray`, pthreads, runtime context trace counters, and helper `CheckTraceState`.

## Control flow
Tests create thread arrays and exercise trace part allocation/recycling under different thread counts and finish states. `CheckTraceState` verifies counts for total, finished, excess, and recycled trace parts.

## Dependencies
It depends on `tsan_trace.h`, `tsan_rtl.h`, pthreads, and gtest.

## Integration points
Trace parts are written during instrumentation, replayed by report generation, and recycled during `ThreadContext::OnFinished`.

## Risks
Trace retention thresholds balance memory usage against report reconstructability. Recycling too early loses race history; recycling too late increases memory.

## Test/build signals
Passing trace tests indicates part lifecycle thresholds and counters match expectations.
