# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/TestTracer.cpp

## Purpose
This file implements `trace::TestTracer`, a small in-memory `EventTracer` for unit tests. It records metric values by metric name and label and lets tests retrieve and clear them.

## Important APIs/data structures
Implemented methods are `TestTracer::record(const Metric&, double, StringRef)` and `TestTracer::takeMetric(StringRef Metric, StringRef Label)`. Data is stored in `llvm::StringMap<llvm::StringMap<std::vector<double>>> Measurements`, guarded by `std::mutex`.

## Control flow
`record` locks the mutex and appends the metric value under `Measurements[Metric.Name][Label]`. `takeMetric` locks, finds the metric and label, moves the vector of values out, clears the stored vector, and returns an empty vector when no data exists.

## Dependencies
It depends on `TestTracer.h`, `support/Trace.h`, LLVM string references/maps through the header, `<mutex>`, and `<vector>`.

## Integration points
`TestTracer` is used by trace and memory-tree unit tests to observe metrics emitted through clangd's active trace session without writing logs or CSV output.

## Risks
Thread safety matters because traced code can emit metrics from multiple threads. `takeMetric` is destructive, so tests must account for read-and-clear behavior.

## Test/build signals
It is validated indirectly by `TraceTests.cpp` and `MemoryTreeTests.cpp`, which expect recorded metrics to appear with exact labels and to be cleared after retrieval.
