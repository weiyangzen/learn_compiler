# Research: sources/llvm-project/lldb/source/Symbol/LineTable.cpp

## Purpose
`LineTable.cpp` implements sorted address-to-source mapping for a compile unit. It stores compact line-table entries, converts them to `LineEntry` objects, searches by address or source file/line, dumps descriptions, reports contiguous address ranges, and can relink entries through a file-address remapping.

## Important APIs/data structures
- `LineTable` owns a `CompileUnit *` and an ordered `m_entries` vector.
- `Entry` records file address, line, column, file index, and line-table flags; `Sequence` groups entries before insertion.
- `LessThanBinaryPredicate` defines deterministic entry/sequence ordering with special handling for terminal and prologue-end entries.
- Insertion APIs include `InsertLineEntry()`, `AppendLineEntryToSequence()`, and `InsertSequence()`.
- Lookup APIs include `lower_bound()`, `GetLineEntryIndexRange()`, `FindLineEntryByAddress()`, `FindLineEntryIndexByFileIndex()`, and `FindLineEntriesForFileIndex()`.
- Conversion and reporting APIs include `ConvertEntryAtIndexToLineEntry()`, `Dump()`, `GetDescription()`, `GetContiguousFileAddressRanges()`, and `LinkLineTable()`.

## Control flow
Constructors either start empty or stable-sort supplied sequences and concatenate entries. Single-entry insertion upper-bounds into the sorted vector. Sequence append replaces a duplicate-address final entry and preserves prologue-end information when possible. Sequence insertion appends when naturally ordered or inserts only at sequence boundaries. Address lookup verifies module identity, upper-bounds by file address, backs up to a possibly containing non-terminal entry, and converts to a `LineEntry`. Conversion resolves file addresses through the module, adjusts terminal entries by one byte for section resolution, computes byte size from the next entry, and resolves support-file indexes through the compile unit. Source lookup delegates to a templated implementation in the header using either one file index or a vector. `LinkLineTable()` walks existing entries, maps file addresses through a `FileRangeMap`, terminates sequences when linked ranges become non-contiguous, drops unmapped entries, and inserts rebuilt sequences into a new table.

## Dependencies
The file depends on `CompileUnit`, `Module`, `Address`, `AddressRange`, `Section`, `LineEntry`, `SourceLocationSpec`, `SymbolContextList`, `SupportFileList`, `FileAddressRanges`, LLVM sorting/search helpers, and range-map types.

## Integration points
Compile units lazily own line tables and use them for source lookup. Functions use line tables for source ranges and prologue-size estimation. Address-to-source resolution, breakpoint placement, stepping, source display, and symbol-context construction all depend on correct line-table ordering and conversion.

## Risks
The table relies on strict sorted ordering and terminal entries to define ranges. Duplicate file addresses are treated as illegal DWARF and replaced, which improves one-to-one mapping but can discard producer detail. Terminal entries require address decrement/re-slide handling to resolve correctly. `ConvertEntryAtIndexToLineEntry()` assumes support-file indexes are valid. Relinking is complex around gaps, unmapped ranges, and sequence termination. Address lookup returns false when the query module differs from the compile unit module.

## Test/build signals
Tests should cover sequence sorting/insertion, duplicate-address replacement and prologue-end preservation, terminal-entry range behavior, address lookup at boundaries, file-index lookup for one and multiple indexes, line-table dumping, contiguous file-address range extraction, relinking across contiguous and non-contiguous mapped ranges, unmapped entries, and invalid support-file indexes.
