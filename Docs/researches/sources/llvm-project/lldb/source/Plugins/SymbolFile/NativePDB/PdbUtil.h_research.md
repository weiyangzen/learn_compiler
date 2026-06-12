# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbUtil.h

## Purpose
`PdbUtil.h` declares NativePDB utility types and functions that convert CodeView/PDB records into LLDB symbol, type, address, and variable concepts.

## Important APIs/data structures
`CVTagRecord` wraps class/struct/interface, union, and enum CodeView records behind a common tag-record interface with kind, name, and compiler-context kind accessors. `SegmentOffset`, `SegmentOffsetLength`, and `VariableInfo` represent common decoded record data.

Declared helpers translate symbol/type enums, test symbol address/code properties, extract segment/offset ranges, validate records, detect forward/tag/class records, translate member access, get field-list and modifier target types, drop name scopes, extract variable names and locations, map simple kinds to LLDB basic types and sizes, choose the best declaration for a PDB type, and compute type sizes.

## Control flow
Callers pass raw `CVSymbol`, `CVType`, or `PdbTypeSymId` values to these helpers to centralize CodeView deserialization and conversion decisions. Variable-location callers receive a populated `VariableInfo` with a `DWARFExpressionList`.

## Dependencies
The header depends on LLDB `DWARFExpression`, `Variable`, enumerations, LLVM CodeView symbol/type records, LLVM PDB types, `PdbSymUid`, and standard tuple/utility headers.

## Integration points
The declarations are consumed throughout the NativePDB plugin, especially `PdbIndex`, `CompileUnitIndex`, `PdbAstBuilderClang`, and `SymbolFileNativePDB`.

## Risks
The utility surface is broad and central. Changes to enum mapping, type sizing, or variable-location decoding can affect symbol lookup, AST construction, and expression evaluation simultaneously. `CVTagRecord` uses a union of non-trivial CodeView records and must be constructed carefully through its factory.

## Test/build signals
Build signals include all NativePDB sources compiling against this shared helper API. Runtime tests should exercise symbol classification, type lookup, AST context construction, and variable evaluation because all depend on these declarations.
