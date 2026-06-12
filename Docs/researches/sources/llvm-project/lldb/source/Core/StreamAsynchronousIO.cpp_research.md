# Research: sources/llvm-project/lldb/source/Core/StreamAsynchronousIO.cpp

## Purpose

`StreamAsynchronousIO.cpp` implements a `Stream` subclass that buffers text and emits it through `Debugger::PrintAsync()`. It is used for asynchronous stdout/stderr-style output that should be delivered through the debugger's async IO path.

## Important APIs and Data Structures

- `StreamAsynchronousIO` derives from `Stream` and stores a `Debugger` reference, accumulated `std::string` data, and a `ForSTDOUT` selector.
- `WriteImpl()` appends bytes to the buffer and reports all bytes consumed.
- `Flush()` sends non-empty buffered data to `Debugger::PrintAsync()` and clears the buffer.
- The destructor flushes pending data.

## Control Flow

Callers write bytes into the stream, which only appends to `m_data`. On explicit flush or destruction, the stream checks for non-empty data, dispatches it with the stdout/stderr selector, and clears the accumulation.

## Dependencies

The implementation depends on `Debugger`, the base `Stream` API, LLDB byte-order and color settings, and `Debugger::PrintAsync()`.

## Integration Points

This stream is a bridge from code that expects a `Stream` interface to debugger-managed asynchronous output. It preserves debugger color configuration via the base `Stream` constructor and routes final output to the debugger async print path.

## Risks

Output is buffered until flush/destruction, so long-lived streams can delay user-visible data. There is no internal locking, so callers must avoid concurrent writes unless the owning path serializes access. `WriteImpl()` always returns `length`, so downstream errors from async printing are not surfaced here.

## Test/Build Signals

Build signals include Core stream subclasses compiling. Runtime signals include buffered async stdout/stderr output appearing after flush, destructor flush behavior, color setting propagation, and no duplicate or dropped text after repeated flush calls.
