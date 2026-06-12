# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/MemoryTreeTests.cpp

## Purpose
This file tests `MemoryTree`, clangd's hierarchical memory accounting structure, and its integration with tracing metrics.

## Important APIs/data structures
Important APIs include `MemoryTree::addUsage`, `child`, `detail`, `children`, `total`, and free function `record`. The tests use `trace::Metric`, `trace::TestTracer`, and `llvm::BumpPtrAllocator` for detailed-node storage.

## Control flow
The basic tests add usage to roots and child nodes and check totals. Detail-node tests compare behavior with and without an allocator: without details, detailed children merge into normal children; with details, detail nodes are visible. The `Record` test builds a nested tree, records it under a metric label prefix, and verifies emitted measurements for every path.

## Dependencies
It depends on `support/MemoryTree.h`, `support/TestTracer.h`, `support/Trace.h`, LLVM allocator support, and gtest/gmock.

## Integration points
`MemoryTree` is used for clangd memory reporting, and `record` publishes the tree through the trace metric system. This test links memory accounting with the test tracer implementation.

## Risks
Incorrect aggregation can underreport or double-count memory. Detail-node behavior is subtle because callers may request compact merged output or detailed allocator-backed output. Trace label path construction is also part of the public diagnostic signal.

## Test/build signals
Passing means totals, child aggregation, optional details, and trace metric emission all match expected memory tree semantics.
