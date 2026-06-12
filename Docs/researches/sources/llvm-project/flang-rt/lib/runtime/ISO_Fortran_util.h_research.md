# Research: sources/llvm-project/flang-rt/lib/runtime/ISO_Fortran_util.h

## Purpose

`ISO_Fortran_util.h` provides internal helpers for establishing and validating CFI descriptors used by the ISO C binding implementation.

## Important APIs/Data Structures

`IsCharacterType`, `IsAssumedSize`, `MinElemLen`, `VerifyEstablishParameters`, and `EstablishDescriptor` are the main helpers.

## Control Flow

Validation checks attribute, rank, base-address/allocatable constraints, extents, type range, descriptor nullness, and element length rules. Descriptor establishment fills base address, element length, version, rank, type, attribute, extra, and dimension lower bounds/extents/strides.

## Dependencies

It depends on runtime descriptors, `Terminator`, `TypeCode`, CFI wrapper definitions, and C allocation headers.

## Integration Points

`ISO_Fortran_binding.cpp` uses these helpers to share validation logic between public CFI establishment and internal descriptor construction.

## Risks

Internal and external callers have different rules for `CFI_type_other` and element length. `MinElemLen` crashes for unimplemented CFI type codes, so validation must catch invalid types first.

## Test/Build Signals

Build signals are inclusion by CFI implementation. Tests should cover establish validation failures, character/non-character element lengths, assumed-size detection, and stride computation for ranked descriptors.
