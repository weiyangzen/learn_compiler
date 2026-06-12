# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/non_const_comparator.incomplete.verify.cpp

## Purpose
Ensures libc++ does not diagnose non-const comparator callability too early when associative containers are named with incomplete key types.

## Important APIs/Data Structures
Templates `test_set` and `test_map` name set/multiset/map/multimap types using `KeyDerived*` before `KeyDerived` is complete and `std::less<KeyBase*>` as comparator.

## Control Flow
Each helper names the container type, instantiates `value_type`, completes `KeyDerived`, then ODR-uses the container. Function `f` expects no diagnostics for all four ordered containers.

## Dependencies
Includes `<set>`, `<map>`, and `<functional>`; unsupported in C++03.

## Integration Points
Protects delayed diagnostics and incomplete-type friendliness for associative container declarations.

## Risks
The test does not use a truly bad comparator; it checks diagnostic timing. It relies on verify no-diagnostics behavior.

## Test/Build Signals
Clang verify signal is `expected-no-diagnostics`.
