# Research: sources/llvm-project/lldb/unittests/DAP/FifoFilesTest.cpp

## Purpose
This file tests named FIFO creation, cleanup, JSON transfer, and timeout behavior for DAP FIFO file utilities. It validates the IPC helper path used when DAP components communicate through filesystem FIFOs.

## Important APIs/data structures
The suite exercises `CreateFifoFile`, `FifoFileIO`, `SendJSON`, and `ReadJSON`. The local `MakeTempFifoPath` uses `llvm::sys::fs::createUniquePath` to create a unique absolute FIFO path.

## Control flow
`CreateAndDestroyFifoFile` creates a FIFO, checks it exists, resets the owning object, and checks the file is removed. `SendAndReceiveJSON` starts writer and reader threads over the same FIFO, sends a JSON object, and validates fields on the read object. `ReadTimeout` and `WriteTimeout` call the corresponding operation without a peer and expect failure after a short timeout.

## Dependencies
The test depends on `FifoFiles.h`, LLVM filesystem support, LLVM JSON values, LLVM error matchers, gtest, and C++ threads/chrono.

## Integration points
FIFO I/O is an adapter-level integration point between process/file descriptors and DAP JSON payloads. Cleanup semantics prevent stale files in temp directories and timeout semantics prevent tests or clients from hanging indefinitely.

## Risks
Timing-based timeout tests can be sensitive on slow machines. The suite does not cover malformed JSON, multiple messages, cancellation, permission errors, or platform behavior where FIFOs are unsupported.

## Test/build signals
Passing tests show that FIFO lifecycle, basic JSON send/receive, and timeout handling work. Failures point to filesystem support, ownership cleanup, blocking I/O, or JSON framing regressions.
