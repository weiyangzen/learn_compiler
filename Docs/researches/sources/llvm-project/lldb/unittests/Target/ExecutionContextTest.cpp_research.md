# Research: sources/llvm-project/lldb/unittests/Target/ExecutionContextTest.cpp

## Purpose
This file tests `ExecutionContext::GetByteOrder` resolution when no context, a target context, or a process context is available.

## Important APIs/Data Structures
Important APIs and types include `ExecutionContext`, `Debugger`, `Target`, `Process`, `PlatformLinux`, `ArchSpec`, and a local `DummyProcess` implementation.

## Control Flow
The fixture initializes file-system, host, and Linux platform subsystems. Tests assert that an empty execution context returns host byte order, a target-backed context returns the target architecture byte order, and a process-backed context returns the process byte order.

## Dependencies
Dependencies include LLDB core/target/platform classes, Linux platform plugin initialization, endian utilities, gtest, and basic host/file-system setup.

## Integration Points
Byte order affects memory reading, expression evaluation, register interpretation, and object decoding. These tests ensure `ExecutionContext` chooses the most specific available byte order.

## Risks
If context precedence changes, LLDB may decode target data using host endianness. The dummy process must remain sufficiently complete for process-backed context construction.

## Test/Build Signals
Signals are equality between `GetByteOrder` and host, target architecture, or process byte-order values. Failures point to context precedence or initialization regressions.
