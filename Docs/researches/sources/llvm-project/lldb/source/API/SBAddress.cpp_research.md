# Research: sources/llvm-project/lldb/source/API/SBAddress.cpp

## Purpose
`SBAddress.cpp` implements the public `lldb::SBAddress` wrapper around `lldb_private::Address`. It gives API clients a stable handle for section-offset and load-address based addresses, plus symbol-context queries rooted at an address.

## Important APIs/Data Structures
The main state is `std::unique_ptr<Address> m_opaque_up`. Constructors build an empty `Address`, copy an existing private `Address`, derive a section-offset address from `SBSection`, or resolve a load address in an `SBTarget`. Key APIs include `SetAddress`, `SetLoadAddress`, `OffsetAddress`, `GetFileAddress`, `GetLoadAddress`, `GetSection`, `GetOffset`, `GetModule`, `GetSymbolContext`, `GetCompileUnit`, `GetFunction`, `GetBlock`, `GetSymbol`, and `GetLineEntry`.

## Control Flow
Most methods validate the wrapped address and then delegate to `Address`. Load-address resolution flows through `Target::ResolveLoadAddress`; unresolved values clear the object or remain invalid. Symbol-context helpers call `Address::CalculateSymbolContext` with the requested scope and wrap the resulting private objects in SB classes.

## Dependencies
This file depends on SB wrappers for `SBTarget`, `SBSection`, `SBModule`, `SBSymbolContext`, `SBCompileUnit`, `SBFunction`, `SBBlock`, `SBSymbol`, `SBLineEntry`, and `SBStream`. Private dependencies include `Address`, `Module`, `Section`, `Target`, and symbol context types.

## Integration Points
`SBAddress` is used by breakpoints, block ranges, compile-unit line entries, symbols, and target memory operations as the public transport for resolved code/data locations. It bridges user-facing load addresses with target-specific section load lists.

## Risks
Address validity depends on target/module lifetime and section mapping. A load address can become stale across process relaunches or changed section load lists. Returning C strings and wrapped private pointers assumes the underlying LLDB internals remain alive.

## Test/Build Signals
Build coverage should catch API signature drift against `lldb/API/SBAddress.h`. Runtime coverage should include invalid addresses, section-offset addresses, load-address resolution through an `SBTarget`, symbol-context lookups, and description output.
