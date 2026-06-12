# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ReadMemoryRequestHandler.cpp

## Purpose
Implements DAP `readMemory`.

## Important APIs/data structures
Uses `ReadMemoryArguments`, `ReadMemoryResponseBody`, encoded memory reference plus offset, raw byte buffer, `SBProcess::ReadMemory`, and `unreadableBytes`.

## Control flow
Computes raw address, requires the process to be stopped, allocates at least one byte so zero-byte reads can probe dereferenceability, reads memory, reports address, marks unreadable trailing bytes on partial failure, and trims returned data to actual requested/read size.

## Dependencies
Depends on `DAP`, `JSONUtils`, request framework, LLDB process memory APIs, and LLVM string extras.

## Integration points
Consumes memory references produced by evaluate/variables and complements write-memory/data-breakpoint features.

## Risks
Reading from invalid or sparse memory may partially succeed. The forced one-byte allocation for count zero must still return zero bytes.

## Test/build signals
Tests should cover stopped requirement, zero-count probe, valid read, partial read, unreadable region, offset handling, and invalid memory reference behavior.
