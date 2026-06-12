# Research: sources/llvm-project/libcxx/include/__flat_map/sorted_unique.h

## Purpose

`sorted_unique.h` defines the C++23 tag type used to tell flat unique-key containers that an input sequence is already sorted and contains no equivalent keys.

## Important APIs and Data Structures

- `struct sorted_unique_t` is an explicit tag type.
- `inline constexpr sorted_unique_t sorted_unique{}` is the public tag object.
- The definition is guarded by `_LIBCPP_STD_VER >= 23`.

## Control Flow

The header has no runtime logic. It participates in overload selection for constructors and insertions that can skip sorting and duplicate removal. The receiving container verifies the promised invariant with semantic assertions.

## Dependencies

It depends only on libc++ configuration support from `<__config>`, including namespace macros and the C++23 gate.

## Integration Points

`flat_map` and `flat_set` consume this tag in container, iterator, range, and initializer-list overloads. Deduction guides also use it so pre-sorted unique inputs deduce the expected flat unique-key container type.

## Risks

The tag's correctness depends entirely on caller input. Invalid use can leave the container with broken ordering or duplicate keys when assertions are not active. It also has a narrower contract than `sorted_equivalent_t`, so using it for multi-container inputs with duplicates would violate unique-container assumptions.

## Test/Build Signals

Signals include C++23-only visibility, overload resolution when `sorted_unique` is supplied, correct fast construction without duplicate removal for valid input, assertion diagnostics for unsorted or duplicate keys in debug/hardened configurations, and compilation through flat-map and flat-set deduction guides.
