# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbIndex.h

## Purpose
`PdbIndex.h` declares `PdbIndex`, NativePDB's lazy facade over LLVM native PDB streams. It centralizes access to PDB file streams, compile-unit indexing, address-to-module mapping, and symbol-record reads.

## Important APIs/data structures
`PdbIndex` stores pointers to `PDBFile`, DBI, TPI, IPI, info, publics, globals, and symbol-record streams. It owns `CompileUnitIndex m_cus`, an interval-map allocator, `m_va_to_modi` for virtual-address-to-module lookup, and a load address.

Public APIs include `create`, load-address setters/getters, `ParseSectionContribs`, stream accessors, `compilands`, `MakeVirtualAddress`, `FindSymbolsByVa`, `ReadSymbolRecord`, `GetModuleIndexForAddr`, and `GetModuleIndexForVa`.

## Control flow
Callers create a `PdbIndex` from a mapped `PDBFile`, set the module load address, parse section contributions, and then use stream accessors or higher-level lookup helpers. Compile-unit data and address-to-symbol maps are built lazily as specific modules are queried.

## Dependencies
The header depends on LLDB address types, LLVM interval maps, LLVM native PDB stream types, `CompileUnitIndex`, and `PdbSymUid`.

## Integration points
It is the primary data provider for `SymbolFileNativePDB`, `PdbAstBuilderClang`, `PdbUtil`, and compile-unit indexing. It relies on LLVM native PDB support and LLDB's module load address model.

## Risks
Most members are raw pointers into an externally owned `PDBFile`; lifetime must be managed so the file outlives the index. The interval map stores closed ranges, so callers must preserve half-open-to-closed conversions. Load-address changes after indexing can invalidate address assumptions.

## Test/build signals
Tests should verify stream access, compile-unit caching, load-address-sensitive virtual address conversion, module lookup by address, and symbol lookup by VA for PDB-backed targets.
