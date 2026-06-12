# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/non-tbp-dio.h

## Purpose

`non-tbp-dio.h` declares the table used to identify non-type-bound defined I/O procedures visible in a scope. It complements type-bound special bindings stored in derived-type metadata.

## Important APIs/Data Structures

`NonTbpDefinedIoFlags`, `NonTbpDefinedIo`, and `NonTbpDefinedIoTable` are the central contracts. `NonTbpDefinedIoTable::Find()` looks up a procedure by `typeInfo::DerivedType` and `common::DefinedIo` kind.

## Control Flow

Lowering emits table entries for relevant derived types and defined I/O generics. Runtime I/O asks `Find()` for the current derived type and read/write direction; a null procedure can intentionally hide an outer-scope specific.

## Dependencies

The header depends on Fortran constants, runtime API attributes, `typeInfo::DerivedType`, and `common::DefinedIo` values. It is marked with offload API grouping for host/device builds.

## Integration Points

NAMELIST and descriptor I/O pass these tables into work-queue I/O tickets so derived-type formatted or unformatted I/O can honor Fortran scoping rules.

## Risks

The table must reflect visibility exactly, including `IMPORT, NONE` and `IMPORT, ONLY:` hiding. `ignoreNonTbpEntries` changes lookup semantics, and `DefinedIoInteger8` must match lowered dummy argument ABI for `UNIT=` and `IOSTAT=`.

## Test/Build Signals

Build signals are successful host and device compilation. Runtime tests should cover table lookup, null hiding entries, type-bound fallback behavior, polymorphic DTV flags, and default-integer-8 defined I/O calls.
