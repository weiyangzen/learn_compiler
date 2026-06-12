# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_addrhashmap_test.cpp

## Purpose
`sanitizer_addrhashmap_test.cpp` tests the sanitizer address-keyed hash map implementation.

## Important APIs/Data Structures
It uses `AddrHashMap<Value, 11>`, `MapTy::Handle`, `Value {addr, val}`, `ExistsInReferenceMap()`, and the `TEST(AddrHashMap, Basic)` gtest.

## Control Flow
The test creates and mutates map handles, verifies created/existing states, stores values keyed by addresses, mirrors expected data in `std::unordered_map`, and uses iteration callbacks to ensure every sanitizer map entry exists in the reference map.

## Dependencies
It depends on `sanitizer_addrhashmap.h`, gtest, `std::unordered_map`, and sanitizer integer types.

## Integration Points
AddrHashMap is used by sanitizer runtime components such as Windows weak callback tracking, so this test protects lookup, creation, update, and iteration semantics.

## Risks
The test covers basic single-threaded behavior, not heavy concurrent access. Callback correctness depends on the reference map staying synchronized with sanitizer map mutations.

## Test/Build Signals
Build signal is inclusion in `SANITIZER_UNITTESTS`; runtime signal is `AddrHashMap.Basic` passing with created/existing flags and callback validation intact.
