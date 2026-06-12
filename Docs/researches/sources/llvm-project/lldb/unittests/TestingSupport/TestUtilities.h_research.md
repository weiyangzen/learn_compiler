# Research: sources/llvm-project/lldb/unittests/TestingSupport/TestUtilities.h

## Purpose
This header declares shared LLDB unit-test utilities for error assertions, JSON formatting, fixture path lookup, one-time debugger initialization, YAML-backed test files, and JSON round-tripping.

## Important APIs/Data Structures
`ASSERT_NO_ERROR` emits detailed GoogleTest fatal failures for `std::error_code`. `TestUtilities` owns `g_debugger_initialize_flag`. `TestFile` wraps an object-file buffer and can produce a `ModuleSpec` or temp file. `roundtripJSON` serializes and parses a type through LLVM JSON.

## Control Flow
Most functions are declarations implemented in the `.cpp`; `moduleSpec`, `dataBuffer`, and `roundtripJSON` are inline helpers. `moduleSpec` creates a module specification backed by `DataBufferUnowned`.

## Dependencies
The header depends on `ModuleSpec`, `DataBuffer`, LLVM `Twine`, error, filesystem, JSON, raw streams, and the C++ standard string library.

## Integration Points
This is common infrastructure for LLDB tests involving modules, YAML object generation, JSON serialization, and debugger lifecycle.

## Risks
`DataBufferUnowned` references the `TestFile` buffer, so module specs must not outlive the backing `TestFile` incorrectly. The assertion macro is intended for tests only.

## Test/Build Signals
Compilation failures indicate changes in LLDB module/data-buffer APIs or LLVM JSON parse/format contracts.
