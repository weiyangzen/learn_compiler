# Research: sources/llvm-project/libcxx/include/__vector/comparison.h

## Purpose
Defines non-member comparison operators for `std::vector`.

## Important APIs/Data Structures
`operator==`, pre-C++20 relational operators, and C++20 `operator<=>` compare two `vector<T, Alloc>` instances.

## Control Flow
Equality compares sizes and then uses `std::equal`. Lexicographical ordering uses `lexicographical_compare`; spaceship uses `lexicographical_compare_three_way` with synthesized three-way comparison.

## Dependencies
Uses algorithm comparison headers, synth-three-way support, config macros, and vector forward declarations.

## Integration Points
Public vector API separated from the main vector definition to keep comparison logic modular.

## Risks
`vector<bool>` proxy references must still compare correctly through iterators. C++20 removal of relational operators must match standard gates.

## Test/Build Signals
Runtime/constexpr tests should cover equal/different sizes, lexicographic ordering, vector<bool>, custom element comparisons, and standard-version operator availability.
