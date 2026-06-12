# Research: sources/llvm-project/libcxx/include/__utility/element_count.h

## Purpose
Defines a strong tag type for APIs that take counts of elements rather than bytes.

## Important APIs/Data Structures
`enum class __element_count : size_t {}` carries a count in a type-distinct form.

## Control Flow
The type has no functions; callers construct it from a size value to disambiguate allocation/deallocation APIs.

## Dependencies
Includes `size_t` and `__config`.

## Integration Points
Used by low-level allocation helpers such as `__libcpp_allocate` and `__libcpp_deallocate` to make units explicit.

## Risks
Because it is an enum class, conversions must be intentional. Mixing byte and element counts would be a correctness bug in allocation code.

## Test/Build Signals
Build coverage comes from allocation helper call sites and compile checks that the type is size-compatible but unit-distinct.
