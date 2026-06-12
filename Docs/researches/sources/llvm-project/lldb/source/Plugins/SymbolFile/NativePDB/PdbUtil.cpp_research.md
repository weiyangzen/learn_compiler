# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbUtil.cpp

## Purpose
`PdbUtil.cpp` implements utility functions for NativePDB symbol/type classification, type sizing, source-level variable information, CodeView-to-PDB enum translation, UDT handling, and variable-location range construction.

## Important APIs/data structures
The file implements `CVTagRecord`, `CVSymToPDBSym`, `CVTypeToPDBType`, `SymbolHasAddress`, `SymbolIsCode`, `GetSegmentAndOffset`, `GetSegmentOffsetAndLength`, UDT/tag predicates, access translation, field-list lookup, modifier unwrapping, scope-name dropping, variable name/location extraction, simple type-to-LLDB type and size mapping, best declaration selection, and `GetSizeOfType`.

Variable-location support uses internal `MemberLocations` and a `RangeMap` to merge CodeView defrange records into `DWARFExpressionList` ranges, including composite values split across registers.

## Control flow
Symbol/type helpers switch on CodeView record kinds and deserialize the needed record type. Variable parsing first extracts name/type, then for simple storage records creates one location expression. For `S_LOCAL`, it walks following defrange records until a non-location record appears, builds address ranges with gaps removed, creates DWARF expressions for register/frame/VFrame locations, merges overlapping ranges, and finally adds expressions to the result list.

Type-size logic handles simple types directly, follows modifiers, resolves forward UDTs to full declarations, and deserializes arrays, pointers, classes, unions, enums, and bitfields as needed.

## Dependencies
The implementation depends on `PdbUtil.h`, `DWARFLocationExpression`, `PdbIndex`, `PdbSymUid`, LLVM CodeView symbol/type visitors and deserializers, PDB DBI/TPI streams, MSVC undecorated-name parsing, register mapping, LLDB `Block`, `Variable`, logging, assertions, and enumerations.

## Integration points
This utility layer is used by `PdbIndex`, `CompileUnitIndex`, `PdbAstBuilderClang`, `SymbolFileNativePDB`, and variable parsing. It is the bridge between raw CodeView record forms and LLDB concepts such as symbol kinds, compiler basic types, access types, variable ranges, and DWARF expression lists.

## Risks
Many paths use `cantFail` after assuming record kinds are valid; malformed PDB records can assert or terminate in debug builds. Variable-location handling explicitly leaves several MSVC-generated defrange kinds unimplemented. Range merging is subtle, especially when optimized variables occupy overlapping or split locations.

## Test/build signals
Tests should cover symbol/type enum translation, address extraction for each supported symbol kind, forward UDT resolution, simple and compound type sizes, local/global/thread/static/constant variable names, register/frame/VFrame variable locations, defrange gaps, composite register pieces, and unsupported defrange behavior.
