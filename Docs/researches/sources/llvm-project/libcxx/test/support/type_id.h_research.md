# Research: sources/llvm-project/libcxx/test/support/type_id.h

## Purpose
Provides stable per-type and per-argument-list identifiers for tests that need to record which overload or constructor form was selected.

## Important APIs/Data Structures
TypeID, makeTypeIDImp<T>(), TypeWrapper<T>, makeTypeID<T>(), ArgumentListID<Args...>, makeArgumentID<Args...>.

## Control Flow
A function-template static TypeID is initialized from __PRETTY_FUNCTION__ or __FUNCSIG__; pointer identity of the static object gives equality for a specific template instantiation.

## Dependencies
Depends on <string>, <cassert>, and test_macros.h; requires C++11 or later.

## Integration Points
Used by uses_alloc_types.h and variant_test_helpers.h to record constructor argument packs and visitor forwarding categories.

## Risks
String names are compiler-specific and suitable for diagnostics only; identity relies on one static object per template instantiation and can be affected by ODR misuse across shared objects.

## Test/Build Signals
Build signal is C++11 availability. Runtime tests compare TypeID references/pointers to confirm selected overloads.
