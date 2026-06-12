# Research: sources/llvm-project/compiler-rt/lib/orc/rtti.h

## Purpose

`rtti.h` implements a lightweight, LLVM-style runtime type identification system for the ORC runtime. It avoids dependence on C++ RTTI while supporting typed queries in error handling and other class hierarchies.

## Important APIs and Data Structures

Core APIs are `RTTIRoot`, `RTTIExtends<ThisT, ParentT>`, `classID`, `isA`, and free function template `isa<To>(From)`. Each participating type gets an address-unique class ID via a static local variable.

## Control Flow

`RTTIRoot::isA` compares a requested class ID against the root ID. `RTTIExtends` overrides `isA` to match its own ID or delegate to the parent. The free `isa` helper calls `Value.isA<To>()` for a uniform query syntax.

## Dependencies

The header is self-contained apart from standard C++ support. It uses static local addresses as type IDs and virtual dispatch through the custom hierarchy.

## Integration Points

`error.h` derives `ErrorInfoBase` and `StringError` from this RTTI system, enabling `Error::isA` and `error_cast` without C++ exceptions or dynamic_cast.

## Risks

Every type in the hierarchy must inherit through `RTTIExtends` with the correct parent. Type identity is process-local and address-based, so it is not a serialization ABI. The implementation still uses virtual functions and requires the root anchor definition from `rtti.cpp`.

## Test and Build Signals

Build signals are successful inheritance and key-function linkage. Test signals include `isa` and typed error casts distinguishing base and derived runtime classes correctly.
