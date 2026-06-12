# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbIndex.cpp

## Purpose
`PdbIndex.cpp` implements lazy indexing and lookup helpers over LLVM's native PDB streams. It connects PDB section contributions, module debug streams, symbol records, and virtual addresses for NativePDB symbol resolution.

## Important APIs/data structures
`PdbIndex::create` initializes pointers to DBI, TPI, IPI, info, publics, globals, and symbol-record streams and builds the TPI hash map. `MakeVirtualAddress` converts PDB segment/offset pairs into LLDB virtual addresses using section headers and load address. `ParseSectionContribs` builds an interval map from address ranges to module indices. `FindSymbolsByVa` returns matching `SymbolAndUid` entries for an address.

## Control flow
Creation fails early if any required PDB stream cannot be obtained. Section contributions are visited and inserted into `m_va_to_modi` as closed intervals. Address symbol lookup first finds the owning module by virtual address, lazily creates its compiland item, lazily builds `m_symbols_by_va`, then scans candidate symbols whose start address is not greater than the target and filters by computed address ranges.

`ReadSymbolRecord` reads either a compiland symbol from a module debug stream offset or a global symbol from the global symbol-record stream.

## Dependencies
The implementation depends on `PdbIndex.h`, `PdbUtil`, LLVM CodeView symbol deserialization, PDB DBI/globals/publics/symbol/TPI streams, section contribution visitors, COFF section headers, LLVM errors, LLDB assertions, and invalid-address constants.

## Integration points
`SymbolFileNativePDB`, `CompileUnitIndex`, AST building, line parsing, and variable parsing all use `PdbIndex` as the PDB access layer. The address interval map bridges executable addresses to PDB module indices.

## Risks
`MakeVirtualAddress` assumes valid one-based PDB segment indices and uses the current load address; stale load addresses produce wrong lookups. `FindSymbolsByVa` performs a linear scan over candidate starts up to `upper_bound`, which is correct for overlapping symbols but can be costly for dense maps. Identical COMDAT folding keeps only the first symbol at an address in `BuildAddrToSymbolMap`.

## Test/build signals
Tests should cover stream initialization failures, section contribution parsing, segment/offset conversion, module lookup by address, overlapping code/data symbols, identical-address symbols, and symbol reads from both compiland and global streams.
