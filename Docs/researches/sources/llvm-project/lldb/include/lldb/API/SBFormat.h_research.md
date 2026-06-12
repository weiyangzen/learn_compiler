# Research: sources/llvm-project/lldb/include/lldb/API/SBFormat.h

## Purpose
`SBFormat` wraps LLDB value display format configuration. It gives public clients a typed handle around format entries used by data formatters and value rendering.

## Important APIs/Data Structures
Constructors support default creation, copy, and construction from `lldb::Format`. It has assignment, destructor, `operator bool`, and a protected `GetFormatEntrySP`. The internal representation is an `lldb::FormatEntrySP`.

## Control Flow
Callers create or receive an `SBFormat`, test validity, and pass it into formatting-related APIs. Implementation code extracts the shared format entry through the protected accessor.

## Dependencies
Includes `SBDefines.h` and forward-declares Python/Lua SWIG bridge classes. It depends on `lldb::Format` and `FormatEntrySP` typedefs.

## Integration Points
It integrates with `SBValue::GetFormat`, `SBValue::SetFormat`, and type-format APIs that configure rendering in formatter categories.

## Risks
The header intentionally exposes a very small API, so behavior depends heavily on private formatter entry semantics. ABI compatibility matters because this is a public wrapper over a shared pointer type.

## Test/Build Signals
Tests should validate construction from known `lldb::Format` enum values, boolean validity, propagation into `SBValue` rendering, and script binding availability.
