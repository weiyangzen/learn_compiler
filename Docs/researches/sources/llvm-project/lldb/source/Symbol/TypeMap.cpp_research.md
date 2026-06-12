# Research: sources/llvm-project/lldb/source/Symbol/TypeMap.cpp

## Purpose
`TypeMap.cpp` implements a UID-keyed multimap of `TypeSP` objects. It supports insertion, identity-based uniqueness checks among equal UIDs, removal, iteration, first-result access, and dumping.

## Important APIs/Data Structures
- `m_types` is an ordered associative container keyed by `user_id_t`, storing `TypeSP` values.
- `Insert` inserts non-null types by `type_sp->GetID()`.
- `InsertUnique` avoids inserting the same `Type` object pointer for a UID already present.
- `GetTypeAtIndex`, `FirstType`, `ForEach`, `Remove`, and `Dump` expose collection behavior.

## Control Flow
Insertion uses the type UID as the key and allows multiple distinct type objects with the same UID. `InsertUnique` scans the equal-UID range and compares raw `Type *` identity. `Remove` scans the same equal-UID range and erases the matching shared pointer. Indexed access is linear over map order.

## Dependencies
The file includes LLVM stream headers and LLDB `SymbolFile`, `SymbolVendor`, `Type`, and `TypeMap` declarations. It depends on `Type::GetID` and `Type::Dump`.

## Integration Points
`TypeResults` stores unique search results in `TypeMap`. `SymbolContext::SortTypeList` removes scoped matches from a `TypeMap` as it builds an ordered `TypeList`. Type query and image dump paths can use `FirstType`, iteration, and dump behavior.

## Risks
- Uniqueness is pointer-identity based, not structural type equality; two objects for the same logical type can both be stored.
- Linear indexed access and removal scans can be costly for large maps.
- The mutable `ForEach` permits callbacks to modify shared-pointer entries but not safely erase from the map while iterating.
- Map ordering is by UID, not discovery order.

## Test/Build Signals
Tests should cover duplicate UID insertion, pointer-identity uniqueness, removal from equal-UID ranges, first-type ordering, early-stop iteration, mutable callback behavior, and scoped sorting interactions with `TypeList`.
