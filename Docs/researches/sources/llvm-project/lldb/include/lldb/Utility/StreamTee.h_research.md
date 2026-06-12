# Research: sources/llvm-project/lldb/include/lldb/Utility/StreamTee.h

## Purpose
`StreamTee` is a `Stream` implementation that forwards each write and flush to multiple child streams. It supports duplicating formatted output to several destinations.

## Important APIs/Data Structures
`StreamTee` derives from `Stream` and stores a `std::vector<lldb::StreamSP>` guarded by a recursive mutex. It provides constructors for zero, one, or two streams, copy/assignment, `Flush`, `AppendStream`, `GetNumStreams`, stream lookup and replacement methods, and `WriteImpl`.

## Control Flow
When callers write to the tee, `WriteImpl` locks the stream list and writes the same byte span to each non-null child stream. It returns the minimum bytes written by children. `Flush` similarly locks and flushes each child.

## Dependencies
The header depends on `Stream`, standard climits and mutex.

## Integration Points
It integrates with LLDB command output, logging, or diagnostics that need mirrored output, such as sending text to both an in-memory capture and a user-facing stream.

## Risks
Returning the minimum write count can hide which child failed or partially wrote. Holding the mutex while calling child streams may deadlock if a child re-enters the same tee graph. Null streams are allowed and must be skipped consistently.

## Test/Build Signals
Tests should cover writing to multiple streams, null child entries, partial-write child behavior, flush propagation, replacement, copy semantics, and concurrent access if used from multiple threads.
