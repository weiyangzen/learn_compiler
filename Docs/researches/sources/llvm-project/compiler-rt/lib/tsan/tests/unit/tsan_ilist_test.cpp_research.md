# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_ilist_test.cpp

## Purpose
This file tests TSan's intrusive list implementation.

## Important APIs/data structures
It defines `Node`, `Parent`, and uses `IList` operations with embedded `INode` links.

## Control flow
Tests cover empty lists, one node, multiple nodes, and moving nodes between two lists. They validate front/back, next/previous traversal, queued state, and removal behavior.

## Dependencies
It depends on `tsan_ilist.h` and gtest.

## Integration points
Intrusive lists are used by `Trace` and trace part recycling, so these list invariants support `tsan_trace.h` and thread-finish behavior.

## Risks
Intrusive list nodes cannot be in two lists at once; broken queued-state handling can corrupt trace recycling. Parent/derived node usage tests type flexibility.

## Test/build signals
Passing `IList` tests validates basic list mutation and traversal.
