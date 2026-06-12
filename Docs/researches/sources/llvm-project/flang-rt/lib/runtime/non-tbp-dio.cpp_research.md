# Research: sources/llvm-project/flang-rt/lib/runtime/non-tbp-dio.cpp

## Purpose
`non-tbp-dio.cpp` implements lookup for non-type-bound defined I/O procedures associated with derived types. It supports explicit matches and polymorphic DTV argument matching through parent types.

## Important APIs/Data Structures
The single method is `NonTbpDefinedIoTable::Find(const typeInfo::DerivedType &, common::DefinedIo) const`. It scans `NonTbpDefinedIoTable::item` entries, comparing `derivedType`, `definedIo`, and the `IsDtvArgPolymorphic` flag.

## Control Flow
Lookup first checks each table entry for exact derived type and defined-I/O kind. If an entry has a polymorphic DTV argument, it walks the queried type's parent chain and returns a match on an ancestor type.

## Dependencies
The file includes non-type-bound defined I/O declarations and runtime type-info declarations.

## Integration Points
NAMELIST and descriptor/derived I/O can use this table to find defined formatted or unformatted I/O routines that are not encoded as type-bound special bindings.

## Risks
Pointer identity is used for derived type comparisons, so type-info object uniqueness matters. Search order determines which overload wins when multiple entries could match through inheritance.

## Test/Build Signals
Tests should cover exact type matches, inherited polymorphic matches, nonmatching defined-I/O kinds, table order behavior, and absent-table/null-result paths.
