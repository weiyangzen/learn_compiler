# Research: sources/llvm-project/lldb/tools/lldb-dap/FifoFiles.h

## Purpose
Declares FIFO/named-pipe abstractions for lldb-dap helper communication.

## Important APIs/data structures
`FifoFile` owns a path and pipe handle and provides `Connect`, `WriteLine`, `ReadLine`, and `GetPath`. `CreateFifoFile` returns a shared owner. `FifoFileIO` provides JSON-level `ReadJSON` and `SendJSON` with timeout support.

## Control flow
Callers create a FIFO, optionally connect it, then use `FifoFileIO` for newline-delimited JSON exchange.

## Dependencies
Uses LLDB host pipe type, LLVM errors/JSON, `std::shared_ptr`, and chrono durations.

## Integration points
Integrated with run-in-terminal reverse request support and launcher communication.

## Risks
The interface is blocking by nature and timeout behavior is implemented in the `.cpp`. Shared ownership must keep the FIFO alive while both endpoints communicate.

## Test/build signals
Build validates platform pipe declarations. Tests should exercise creation failures, endpoint timeout messages, and JSON parse failures.
