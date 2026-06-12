# Research: sources/llvm-project/lldb/include/lldb/Core/DumpRegisterInfo.h

## Purpose
`DumpRegisterInfo.h` declares formatting helpers for register metadata. It produces human-readable descriptions of register names, aliases, sizes, invalidation relationships, read-from relationships, register sets, and optional register flag fields.

## Important APIs/Data Structures
`DumpRegisterInfo(Stream &strm, RegisterContext &ctx, const RegisterInfo &info, uint32_t terminal_width)` is the public entry point. `DoDumpRegisterInfo` is exposed for tests and accepts already-expanded primitive fields: names, byte size, invalidated registers, read-from registers, register-set memberships, `RegisterFlags`, and terminal width.

## Control Flow
Production callers pass a `RegisterContext` plus one `RegisterInfo`; the implementation can resolve register numbers into names/sets through the context, then delegates or formats directly. Tests can bypass `RegisterContext` by calling `DoDumpRegisterInfo` with explicit values.

## Dependencies
The header depends on `Stream`, `RegisterContext`, `RegisterInfo`, `RegisterFlags`, and C++ vector/pair containers.

## Integration Points
This utility integrates with register inspection commands and register type/flag display paths. It is separate from register value dumping, which is handled by `DumpRegisterValue.h`.

## Risks
Terminal-width-dependent formatting can make tests brittle unless the width is fixed. Register metadata may refer to other registers by indices that are only meaningful through the active `RegisterContext`.

## Test/Build Signals
Tests should prefer `DoDumpRegisterInfo` for stable metadata rendering and exercise aliases, invalidates, read-from lists, register sets, flags, and narrow terminal widths. Build issues would indicate changed `RegisterInfo` or `RegisterFlags` contracts.
