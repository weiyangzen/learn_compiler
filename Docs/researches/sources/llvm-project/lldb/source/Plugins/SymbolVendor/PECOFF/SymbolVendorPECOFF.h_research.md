# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/PECOFF/SymbolVendorPECOFF.h

## Purpose
Declares the PE/COFF symbol vendor plugin class.

## Important APIs/data structures
`SymbolVendorPECOFF` inherits `SymbolVendor`, defines plugin name `PE-COFF`, and declares constructor, lifecycle, description, and `CreateInstance`.

## Control flow
The plugin manager calls `CreateInstance`; implementation validates PE/COFF modules and attaches external debug representations.

## Dependencies
Includes LLDB `SymbolVendor` and private declarations. Implementation depends on PECOFF object-file support and symbol locators.

## Integration points
Registered in the symbol-vendor registry for PE/COFF module handling.

## Risks
The class has no custom state beyond the base vendor, so factory logic determines all correctness.

## Test/build signals
Header changes should compile with symbol-vendor factory signatures. Runtime tests should confirm plugin name and PE/COFF-only selection.
