# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/TestTracer.h

## Purpose
This header declares `trace::TestTracer`, an RAII test implementation of clangd's `EventTracer` interface.

## Important APIs/data structures
`TestTracer` derives from `EventTracer`, overrides `record`, exposes `takeMetric`, owns a mutex-protected nested `StringMap` of recorded measurements, and owns a `trace::Session` member that installs the tracer while the object lives.

## Control flow
Constructing `TestTracer` initializes `Session S(*this)`, making the tracer active. Runtime metric events call `record`. Tests call `takeMetric` to collect and clear values for one metric/label pair.

## Dependencies
It depends on `support/Trace.h`, LLVM `StringMap` and `StringRef`, and standard `<mutex>`, `<string>`, and `<vector>`.

## Integration points
The header is included by tests that need to observe trace metrics in memory, notably memory-tree and trace tests. The RAII session integrates with clangd's global/current tracing mechanism.

## Risks
Because construction changes active tracing state, lifetime must be scoped carefully in tests. The mutex and destructive read behavior are part of the concurrency and assertion contract.

## Test/build signals
Successful compilation and passing trace-related tests indicate the interface still matches `EventTracer` and that the RAII session activates correctly.
