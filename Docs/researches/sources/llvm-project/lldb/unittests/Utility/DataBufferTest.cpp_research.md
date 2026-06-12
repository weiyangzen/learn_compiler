# Research: sources/llvm-project/lldb/unittests/Utility/DataBufferTest.cpp

## Purpose
Verifies LLVM RTTI classification for LLDB data buffer subclasses.

## Important APIs/Data Structures
Uses `DataBuffer`, `WritableDataBuffer`, `DataBufferHeap`, `DataBufferLLVM`, `WritableDataBufferLLVM`, `DataBufferSP`, LLVM `MemoryBuffer`, `WritableMemoryBuffer`, and `llvm::isa`.

## Control Flow
Creates one heap buffer, one read-only LLVM memory buffer wrapper, and one writable LLVM memory buffer wrapper. Each block checks which base and derived classes `llvm::isa` reports true or false.

## Dependencies
Depends on LLDB data-buffer headers, LLVM casting and memory-buffer support, and GTest.

## Integration Points
Data buffers back binary data, object files, memory reads, and extractor/encoder utilities.

## Risks
Incorrect classof/RTTI wiring can make writable buffers look read-only or make LLVM buffers masquerade as heap buffers, breaking downstream casts.

## Test/Build Signals
Part of `UtilityTests`; failures indicate DataBuffer subclass hierarchy or LLVM-style RTTI changed.
