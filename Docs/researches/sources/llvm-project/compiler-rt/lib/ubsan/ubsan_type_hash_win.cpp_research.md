# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_type_hash_win.cpp

## Purpose

`ubsan_type_hash_win.cpp` implements UBSan dynamic type cache checks for the Microsoft C++ ABI.

## Important APIs and Data Structures

It defines `CompleteObjectLocator` structures, `checkDynamicType()`, and Windows `checkTypeInfoEquality()`.

## Control Flow

The implementation reads the complete-object locator adjacent to the vtable, compares the compiler-emitted expected type info against the object's RTTI, and updates the vptr hash cache on success.

## Dependencies

It depends on MSVC RTTI/vftable layout, `ubsan_type_hash.h`, sanitizer memory helpers, and Windows-target compiler-rt configuration.

## Integration Points

C++ UBSan vptr handlers use this file on Windows targets instead of the Itanium ABI implementation.

## Risks

MSVC RTTI layout differs between relative and absolute encodings. Invalid vtables can make locator reads unsafe if validation is incomplete. Equality semantics must match COMDAT/type-info behavior on Windows.

## Test and Build Signals

Runtime signals include Windows vptr sanitizer tests for valid and invalid dynamic types, cache updates on successful checks, and no Itanium-specific assumptions leaking into Windows builds.
