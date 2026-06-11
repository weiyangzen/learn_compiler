# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolData.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolData.h`
Typed wrapper for variable/data symbols. Important forwarded properties include access, address forms, storage/location details, data kind, type, bit position, token, constant value, qualifiers, and parent relationships; extra helpers are `getLineNumbers()` and `getCompilandId()`. Dependencies include `IPDBRawSymbol` and line-number enumeration. Integration-wise this is the main abstraction for locals, params, globals, and members. Risk/study note: many mutually exclusive location forms exist, so callers must inspect `getLocationType()` before interpreting offsets/registers/slots.
