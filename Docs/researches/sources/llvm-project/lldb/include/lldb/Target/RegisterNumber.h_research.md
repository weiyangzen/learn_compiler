# Research: sources/llvm-project/lldb/include/lldb/Target/RegisterNumber.h

## Purpose
`RegisterNumber.h` defines a small helper that represents a register in one numbering scheme and lazily converts it to other LLDB register numbering schemes during a debug session.

## Important APIs/Data Structures
`RegisterNumber` stores a `RegisterContextSP`, current register number, current `RegisterKind`, a map from `RegisterKind` to register number, and cached register name.

APIs include constructors, default construction plus `init`, assignment, equality/inequality, `IsValid`, `GetAsKind`, `GetRegisterNumber`, `GetRegisterKind`, and `GetName`.

## Control Flow
Initialization captures a thread's register context and the source register kind/number. `GetAsKind` returns cached conversions or asks the register context to convert between schemes, then caches the result. `GetName` resolves the LLDB register info name once available.

## Dependencies
The header depends on `lldb-private.h`, STL `map`, `Thread`, `RegisterContextSP`, `RegisterKind`, and `LLDB_INVALID_REGNUM`.

## Integration Points
Unwind code uses `RegisterNumber` to keep register references portable across DWARF, EH frame, generic, LLDB, and process-plugin numbering. It depends on `RegisterContext::ConvertRegisterKindToRegisterNumber`.

## Risks
The helper is only as accurate as the underlying register context conversion tables. A default-constructed object remains invalid until `init`. Cached conversions can become stale if register info is reconfigured after construction.

## Test/Build Signals
Tests should cover invalid default state, initialization, conversion caching, equality across same/different schemes, name lookup, and conversion failure returning `LLDB_INVALID_REGNUM`.
