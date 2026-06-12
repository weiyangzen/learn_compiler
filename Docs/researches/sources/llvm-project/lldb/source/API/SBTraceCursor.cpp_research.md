# Research: sources/llvm-project/lldb/source/API/SBTraceCursor.cpp

## Purpose

`SBTraceCursor.cpp` implements the public cursor used to iterate and inspect trace items. It wraps `lldb_private::TraceCursor` and exposes direction, navigation, item identity, item kind, errors, events, instructions, addresses, and CPU IDs.

## Important APIs and Data Structures

- `SBTraceCursor` stores a `TraceCursorSP` in `m_opaque_sp`.
- Navigation APIs include `SetForwards()`, `IsForwards()`, `Next()`, `Seek()`, `GoToId()`, and `HasId()`.
- Position APIs include `HasValue()` and `GetId()`.
- Item APIs include `GetItemKind()`, `IsError()`, `GetError()`, `IsEvent()`, `GetEventType()`, `GetEventTypeAsString()`, `IsInstruction()`, `GetLoadAddress()`, and `GetCPU()`.

## Control Flow

The implementation is a thin forwarding layer. Methods instrument the call and immediately call the matching private cursor method. String results are converted through `ConstString` before returning C-string pointers. Validity is a simple non-null shared-pointer check.

## Dependencies

The file depends on `SBTraceCursor`, `Utils.h` string utilities, private `TraceCursor`, trace enums, CPU/address typedefs, and instrumentation.

## Integration Points

Cursors are produced by `SBTrace::CreateNewCursor()` and consumed by API clients walking trace data. They provide the public-facing representation of plugin-specific trace items while preserving the private cursor implementation.

## Risks

Most methods do not guard against a null `m_opaque_sp`; callers must check `IsValid()` before use. Item-specific getters depend on the current item kind, so clients must coordinate `IsError()`, `IsEvent()`, and `IsInstruction()` checks. Direction and seek semantics are implemented by the private cursor and can vary by trace plugin.

## Test/Build Signals

Tests should verify cursor iteration in both directions, seeking by offset and ID, stable item IDs, event/error/instruction classification, address and CPU reporting, and invalid-cursor behavior. Build signals include compatibility with `TraceCursor` method names and trace enum types.
