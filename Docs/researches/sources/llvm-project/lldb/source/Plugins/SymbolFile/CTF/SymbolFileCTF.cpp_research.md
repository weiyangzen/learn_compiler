# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/CTF/SymbolFileCTF.cpp

## Purpose
Implements LLDB's Compact C Type Format symbol-file reader. It detects and parses CTF sections, optionally decompresses them, converts CTF type records into Clang-backed LLDB types, and associates CTF object/function type metadata with existing symbols.

## Important APIs/data structures
Core plugin APIs include `Initialize`, `Terminate`, `CreateInstance`, `CalculateAbilities`, `InitializeObject`, `ParseHeader`, `ParseTypes`, `ParseFunctions`, `ParseObjects`, `ResolveTypeUID`, `CompleteType`, `ResolveSymbolContext`, `FindTypes`, `FindFunctions`, and `FindGlobalVariables`. Important internal structures are `ctf_header_t`, `ctf_stype_t`, CTF kind/flag enums, `m_data`, `m_body_offset`, `m_ast`, `m_comp_unit_sp`, `m_header`, `m_ctf_types`, `m_types`, `m_compiler_types`, `m_functions`, and `m_variables`.

## Control flow
`ParseHeader` locates an `eSectionTypeCTF` section, reads the CTF preamble/header, validates magic/version/offsets/string bounds, and decompresses the body with zlib when the compressed flag is set. `InitializeObject` obtains a C `TypeSystemClang`, creates a synthetic C compile unit, and parses types. `ParseTypes` walks the type section by UID, builds `CTFType` objects, then resolves them into LLDB types. Non-record CTF parse records are discarded after type creation; record records may be retained for lazy completion.

Type creation dispatches by CTF kind: integers map to Clang basic types with signedness checks, modifiers wrap referenced types, typedefs create Clang typedefs, arrays compute element-count size, enums add values, functions build C function types, records start as forward declarations, and forwards create forward struct types. `CompleteType` fills record fields after referenced field types resolve. Function and object parsing walk CTF function/object sections and match entries to existing code/data symbols by symbol-table order, creating LLDB `Function` or global `Variable` objects.

## Dependencies
The implementation depends on LLDB module/object/section/symtab/type/function/variable APIs, `TypeSystemClang`, Clang tag/function type creation, `DataExtractor`, `DWARFExpression` for global variable locations, LLVM error utilities, and conditional zlib support through `LLVM_ENABLE_ZLIB`.

## Integration points
The plugin integrates with LLDB's symbol-file registry, CTF object-file sections, the module symtab, the C type system, global variable lookup, function lookup, type lookup, and symbol-context resolution. It does not add symbols itself; it relies on a preexisting object-file symbol table.

## Risks
Compressed CTF is unavailable when LLVM is built without zlib. Function/object association assumes the CTF entries align with existing debug code/data symbols by sequence, which can be fragile. Several CTF kinds are unsupported, including floats and slices. Field offsets are parsed but `CompleteType` adds fields by size, not explicit bit offset, which may lose layout detail. `FindTypesByRegex` increments match count for every type inspected, not only inserted matches, so `max_matches` limits scans rather than matches.

## Test/build signals
Tests should cover uncompressed and compressed CTF headers, invalid magic/version/offset rejection, integer signedness matching, typedef/modifier/array/enum/function/record creation, lazy record completion, symbol-linked functions and globals, and lookup APIs. Build signals include successful plugin registration and conditional compressed-section behavior depending on `LLVM_ENABLE_ZLIB`.
