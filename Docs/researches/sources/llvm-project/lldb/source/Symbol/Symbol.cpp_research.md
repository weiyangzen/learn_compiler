# Research: sources/llvm-project/lldb/source/Symbol/Symbol.cpp

## Purpose
`Symbol.cpp` implements LLDB's `Symbol` value object: names, type classification, address/value ranges, display/dump behavior, prologue-size inference, re-export resolution, callable-address resolution, disassembly access, synthetic naming, cache encoding/decoding, equality, and JSON parsing.

## Important APIs/Data Structures
- Constructors initialize symbol identity, flags, `Mangled` names, and `AddressRange`.
- `FromJSON` creates address or absolute symbols from `JSONSymbol`.
- `GetDescription`, `Dump`, `GetTypeAsString`, and `GetTypeFromString` present and parse symbol metadata.
- `GetPrologueByteSize` derives code prologue size from function or line-entry data.
- Re-export APIs encode target name/library using `AddressRange` offset and byte-size fields.
- `ResolveCallableAddress`, `GetInstructions`, and `GetDisassembly` connect symbols to target execution/disassembly.
- `Encode` and `Decode` serialize compact symbol cache records.

## Control Flow
Address-valued symbols carry a section-backed base address; absolute or special symbols carry an offset-only value. `GetPrologueByteSize` first asks the resolved `Function`; if absent, it resolves line entries from the module and scans up to six subsequent entries looking for a line change, with sanity checks against symbol size.

Re-export resolution starts with the encoded library/name, finds a matching module by path or basename, avoids cycles with `seen_modules`, searches exported symbols, and recursively follows re-exported libraries when needed. Callable-address resolution rejects undefined symbols, resolves re-exports, handles indirect resolver symbols, and asks `Address::GetCallableLoadAddress`.

Cache encoding packs multiple boolean fields plus the symbol type into a 16-bit bitfield, serializes the `Mangled` name through a string table, records whether the value is section-backed, and stores file address/value, size, and flags. Decoding reverses the process and resolves section-backed file addresses through a supplied section list.

## Dependencies
The file depends on `Address`, `Module`, `ModuleSpec`, `Section`, `Function`, `ObjectFile`, `SymbolVendor`, `Symtab`, `Process`, `Target`, `DataEncoder`, `Stream`, `Disassembler`, `Mangled`, and LLVM `StringSwitch`/JSON helpers.

## Integration Points
`Symtab` stores and indexes `Symbol` objects, calls serialization APIs for cache files, and asks symbols for names/types/addresses. `SymbolContext` uses `CalculateSymbolContext` and display methods. `Target` and `ModuleList` are used to resolve callable and re-exported symbols. `ObjectFile::GetAddressClass` classifies addresses through symbol metadata.

## Risks
- Re-export metadata is stored by casting `ConstString` C-string pointers into address range fields; misuse of those fields for re-exported symbols can corrupt interpretation.
- `GetTypeFromString` lowercases the input but contains mixed-case and typo-like cases such as `variableType` and `additional,`, which may not match intended strings.
- The assignment operator copies `m_size_is_sibling` into `m_size_is_synthesized`, which is suspicious and should be checked against tests.
- Prologue inference depends on line-table quality and can return zero for ambiguous/debug-mismatched symbols.
- `FindSymbolByID` in `Symtab` assumes symbols are sorted by ID; symbol construction order matters for callers using it.

## Test/Build Signals
Relevant tests include JSON validation for address/value exclusivity, symbol cache round trips for every bitfield, re-export resolution and cycle avoidance, synthetic-name lookup, prologue-size heuristics, callable address for resolver/re-exported symbols, disassembly retrieval, and string-to-symbol-type parsing.
