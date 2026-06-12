# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFDataExtractor.h

## Purpose
Declares LLDB's DWARF-specific `DWARFDataExtractor`, a thin subclass of `DataExtractor` with a conversion method to LLVM's DWARF data extractor.

## Important APIs/data structures
The class has a default constructor, a slicing constructor that delegates to `DataExtractor(data, offset, length)`, and `GetAsLLVMDWARF`. It inherits all data reading, byte-order, and address-size APIs from `lldb_private::DataExtractor`.

## Control flow
The intended use is to hold section or subsection bytes as LLDB data and convert them only when LLVM DWARF parsing helpers are needed. The slicing constructor supports creating bounded views over existing DWARF data.

## Dependencies
It depends on LLDB `DataExtractor` and LLVM `DebugInfo/DWARF/DWARFDataExtractor`. It is declared in the `lldb_private` namespace rather than the plugin subnamespace.

## Integration points
`DWARFContext` stores all loaded section data as `DWARFDataExtractor`. `DWARFDebugAranges` converts it to LLVM form to parse `.debug_aranges`. Other local DWARF classes consume it through units and form values.

## Risks
The class is intentionally thin and inherits most behavior, so misuse risks are mostly inherited: wrong byte order/address size or an invalid slice would affect every downstream DWARF parse. The conversion method is non-owning with respect to the underlying bytes.

## Test/build signals
Tests should cover default empty data, slicing behavior, and conversion fidelity. Build health depends on compatibility between LLDB `DataExtractor` and LLVM DWARF extractor APIs.
