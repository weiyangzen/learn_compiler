# Research: sources/llvm-project/lldb/include/lldb/API/SBAddress.h

## Purpose
`SBAddress` is the public API wrapper for LLDB addresses. It represents file and load addresses and exposes symbol-context lookup for client tools.

## Important APIs and Data Structures
Key constructors build empty addresses, copies, section-plus-offset addresses, or load-address-resolved addresses. Important methods include `GetFileAddress`, `GetLoadAddress`, `SetAddress`, `SetLoadAddress`, `OffsetAddress`, `GetSymbolContext`, `GetSection`, `GetModule`, `GetCompileUnit`, `GetFunction`, `GetBlock`, `GetSymbol`, and `GetLineEntry`. The private storage is `std::unique_ptr<lldb_private::Address>`.

## Control Flow
Clients create or set an address, optionally resolve it against an `SBTarget`, then query symbol context. The wrapper delegates all real resolution and lookup to `lldb_private::Address` and friend API classes.

## Dependencies
The header includes `SBDefines.h` and `SBModule.h` and references many SB wrapper types. It depends on private `Address` through opaque ownership.

## Integration Points
`SBAddress` is shared by breakpoints, frames, functions, modules, sections, line entries, instructions, values, and symbol contexts. It is a central bridge between raw addresses and debug-info-aware API objects.

## Risks
File addresses and load addresses have different meanings; clients must resolve with the right target. Invalid addresses can still be represented, so callers must check `IsValid`. Friend access and opaque private storage preserve ABI but require implementation consistency.

## Test/Build Signals
API tests should create addresses from sections and load addresses, compare equality, offset addresses, and resolve symbol contexts. Header self-sufficiency and SWIG binding generation are build signals.
